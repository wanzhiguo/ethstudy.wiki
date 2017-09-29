## Plan outline
+ 1. 使用fabric中的pbft实现代码和ethereal的clique共识算法，共同实现ethereum pbft共识机制；
fabric pbft提供了基本的pbft-core算法，clique提供了签名、验证方法，并设计了带签名的block。
+ 2. 消息传递采用protobuf，沿用fabric中的message.proto，并进行修改；消息传输过程才用ethereum中的ProtocolManager完成，因此engine中需要有一个成员protocolManager对象pm；
+ 3. 新的共识engine名为PBFT，其实现Engine的所有接口函数: Finalize, verifyHeader, Seal. 共识的开始从PBFT.Seal函数开始；
+ 4. 共识的对象为block，与fabric PBFT不同的地方在于fabric对一批tx进行共识，而我们的目标是对候选的block进行共识。


## 具体的实现：
+ 1. fabric的pbft.go和ethereum中的clique.go两个文件合并成pbft.go
merges pbft.go of fabric and clique.go of ethereum into pbft.go
Main modifications;
      1) add a protocolManager to the consensus engine.
      2) remove all execution-related parts from pbft.go. because our design
         does not require any execution of transactions. Executions are already done
         before consensus with engine.Finalize()

+ 2. 修改了message.proto文件，包涵了心的PrePrepare消息，其中含有一个block成员，

protobuf style message for PBFT algorithm.
    - PrePrepare message definition changed

+ 3. Reserve snapshot of clique, may be useful in PBFT consensus algorithm.

+ 4. PBFT algorithm entry point: PBFT.Seal, which calls sendPrePrepare of pbft-core.
    - Bridging Seal() and PBFT algorithm.
