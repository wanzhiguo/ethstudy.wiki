+ 1. merges pbft.go of fabric and clique.go of ethereum into pbft.go
+ 2. clique.go provide a method to sign a block
+ 3. pbft.go provides a method for pbft consensus
+ 4. Main modifications;
      1) add a protocolManager to the consensus engine.
      2) remove all execution-related parts from pbft.go. because our design
         does not require any execution of transactions. Executions are already done
         before consensus with engine.Finalize()

+ 5. Reserve snapshot of clique, may be useful in PBFT consensus algorithm.

+ 6. PBFT algorithm entry point: PBFT.Seal, which calls sendPrePrepare of pbft-core.
    - Bridging Seal() and PBFT algorithm.
+ 7. protobuf style message for PBFT algorithm.
    - PrePrepare message definition changed
