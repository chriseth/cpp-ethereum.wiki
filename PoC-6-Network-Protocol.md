New network protocol & strategy.

### Goals
- Achieve parallel downloads of chain
- Introduce framework that can form basis of Swarm
- Minimise unnecessary block transfers

### Basic Overview

[1 at a time] {
    Clients connect
    Each client offers the TD of their best block.
    Client with best TD is done.
    The client with the worst TD asks peer for full chain just block hashes.
    Chain of hashes is stored in space shared by all peer connections.
}

Additional parameters to Hello: TD (integer, as found in block header), BestHash (hash of the best (i.e. highest TD) known block.

Additional Message types:


GetBlockHashes [ hash : B_32, maxBlocks: P ]: Requests a BlockHashes message of at most maxBlocks entries, of block hashes from the /blockchain/, starting at the parent of block /hash/

BlockHashes [ hash_0: B_32, hash_1: P, .... ] 