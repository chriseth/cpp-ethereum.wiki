New network protocol & strategy.

### Goals
- Achieve parallel downloads of chain
- Introduce framework that can form basis of Swarm
- Minimise unnecessary block transfers

### Basic Overview

[first 3 steps happen one peer at a time.]
- Two peers connect & say Hello. Hello includes the TD & hash of their best block.
- The client with the worst TD asks peer for full chain just block hashes.
- Chain of hashes is stored in space shared by all peer connections.

[next steps can happen for multiple peers in parallel.]
- While there are hashes in the chain of hashes that we don't have in our chain:
  - Find the latest block hash that our peer has (we know the hash of their latest).
  - Ask for N blocks, by giving the N latest hashes. Mark them as on their way so we don't get them from another peer.

### Required Changes

Additional parameters to Hello:
- TD (integer, as found in block header).
- BestHash (hash of the best (i.e. highest TD) known block.

Additional Message types:
- GetBlockHashes [ hash : B_32, maxBlocks: P ]: Requests a BlockHashes message of at most *maxBlocks* entries, of block hashes from the blockchain, starting at the parent of block *hash*.
- BlockHashes [ hash_0: B_32, hash_1: B_32, .... ]
- GetBlocks [ hash_0: B_32, hash_1: B_32, .... ]
- Blocks [ [ <BLOCK_0> ], [ <BLOCK_1> ], ... ]