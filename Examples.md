
Examples from the paper:

Model  | Desc                    | Impl of Remote type
-------|-------------------------|-------
ASync  | send without reply      | Command :: *
Sync   | send and wait for reply | Procedure :: * -> *
Weak   | send monad piecemeal    | Remote a ~ ReaderT Device IO a
Strong | send packet             | Remote a ~ ReaderT Device (StateT [Command] IO) a 
Strong Applicative | send all commands and procedures |Remote a ~ `WriterT [Prim] (State [String]) a` 
Deep & Strong | | Remote a ~ ReaderT Device (StateT ([Command],id) IO) a


### Questions / Design Points

Server
 * Reify of remote requests via RCommand
 * Reify of remote requests via `Transport Command`

Client
 * Monad stack used to implement plumbing; or
 * Deep or Shallow implementation of Remote Monad



