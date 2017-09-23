1. 区块链系统节点结构体为Impl
```
// Impl implementation of the Peer service
type Impl struct {
	handlerFactory HandlerFactory
	handlerMap     *handlerMap
	ledgerWrapper  *ledgerWrapper
	secHelper      crypto.Peer
	engine         Engine
	isValidator    bool
	reconnectOnce  sync.Once
	discHelper     discovery.Discovery
	discPersist    bool
}
```
其中handlerFactory为函数，由GetHandlerFactory()赋值，

```
// NewPeerWithEngine returns a Peer which uses the supplied handler factory function for creating new handlers on new Chat service invocations.
func NewPeerWithEngine(secHelperFunc func() crypto.Peer, engFactory EngineFactory) (peer *Impl, err error) {
	peer = new(Impl)
	peerNodes := peer.initDiscovery()
...
	peer.handlerFactory = peer.engine.GetHandlerFactory()
	peer.chatWithSomePeers(peerNodes)
...
}
```
由EngineImpl代码可看出，GetHandlerFactory实际上就是调用NewConsensusHandler
```
// GetHandlerFactory returns new NewConsensusHandler
func (eng *EngineImpl) GetHandlerFactory() peer.HandlerFactory {
	return NewConsensusHandler
}
```
接下来分析NewConsensusHandler:
```
/ NewConsensusHandler constructs a new MessageHandler for the plugin.
// Is instance of peer.HandlerFactory
func NewConsensusHandler(coord peer.MessageHandlerCoordinator,
	stream peer.ChatStream, initiatedStream bool) (peer.MessageHandler, error) {

	peerHandler, err := peer.NewPeerHandler(coord, stream, initiatedStream)
...
	handler := &ConsensusHandler{
		MessageHandler: peerHandler,
		coordinator:    coord,
	}
...
	handler.consenterChan = make(chan *util.Message, consensusQueueSize)
	getEngineImpl().consensusFan.AddFaninChannel(handler.consenterChan)

	return handler, nil
}
```
从NewConsensusHandler可看出，其实现包涵一个PeerHandler，具备P2P通信的功能；包涵一个MessageHandlerCoordinator.
ConsensusHandler如下：
```
// ConsensusHandler handles consensus messages.
// It also implements the Stack.
type ConsensusHandler struct {
	peer.MessageHandler
	consenterChan chan *util.Message
	coordinator   peer.MessageHandlerCoordinator
}
```
其继承了MessageHandler,并且包含一个channel和一个coordinator.

由上面的分析课可看出，handlerFactory即为NewConsensusHandler，接下来看它什么时候被调用：
在Impl.handleChat中被调用：
```
// Chat implementation of the the Chat bidi streaming RPC function
func (p *Impl) handleChat(ctx context.Context, stream ChatStream, initiatedStream bool) error {
	deadline, ok := ctx.Deadline()
	peerLogger.Debugf("Current context deadline = %s, ok = %v", deadline, ok)
	handler, err := p.handlerFactory(p, stream, initiatedStream)
	defer handler.Stop()
	for {
		in, err := stream.Recv()
		if err == io.EOF {
			peerLogger.Debug("Received EOF, ending Chat")
			return nil
		}
		if err != nil {
			e := fmt.Errorf("Error during Chat, stopping handler: %s", err)
			peerLogger.Error(e.Error())
			return e
		}
		err = handler.HandleMessage(in)
		if err != nil {
			peerLogger.Errorf("Error handling message: %s", err)
			//return err
		}
	}
}
```
上面的代码显示handlerChat调用了handlerFactory，开始处理收到的消息，这里handlerFactory返回一个ConsensusHandler类型的handler，其成员变量coord即为peer；stream开始接收消息，并让handler进行处理。
从以上代码可以看到
1） NewConsensusHandler中的coord实际上就是Impl的实例，即peer。
2） stream为的消息由handler进行处理。


1. innerStack interface implemented by obcBatch.

```
type innerStack interface {
	broadcast(msgPayload []byte)
	unicast(msgPayload []byte, receiverID uint64) (err error)
	execute(seqNo uint64, reqBatch *RequestBatch) // This is invoked on a separate thread
	getState() []byte
	getLastSeqNo() (uint64, error)
	skipTo(seqNo uint64, snapshotID []byte, peers []uint64)

	sign(msg []byte) ([]byte, error)
	verify(senderID uint64, signature []byte, message []byte) error

	invalidateState()
	validateState()

	consensus.StatePersistor
}
```

pbftCore 中包含一个成员类型为innerStack的consumer，即为obcBatch对象，该consumer为pbftCore提供网络通信和签名验证功能。

2. 