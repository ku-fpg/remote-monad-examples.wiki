
Examples from the paper:

Model  | Desc                    | Impl of Remote type
-------|-------------------------|-------
ASync  | send without reply      | Command :: *
Sync   | send and wait for reply | Procedure :: * -> *
Weak   | send monad piecemeal    | Remote a ~ ReaderT Device IO a
Strong | send packet             | Remote a ~ ReaderT Device (StateT [Command] IO) a 
Strong Applicative | | 
Deep & Strong | |


### Questions / Design Points

 * Reify of remote requests?
   * `RCommand` vs `Transport Command`
 * Monad stack used to implement plumbing
 * Deep or Shallow implementation of Remote Monad



