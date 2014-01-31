Ethereum (++) is the C++ proof-of-concept Ethereum command-line client. There is also a proof-of-concept Ethereum Qt-based client; you might want to see [[Using-AlephZero]].

Ethereum (++) can be executed by typing `eth`. It has several command-line switches to customise its behaviour, but in general it will attempt to connect to another peer or seed-node (they're the same thing, really), then become a functioning node in the network, collect transactions, blocks and peers and mining new blocks.

### Usage

`/path/to/eth [options] [host]`

`-l <port>` Specify the port on which to listen for incoming connections (default: 30303).

`-u <ip>` Specify the public IP address of this host (i.e. the address that is visible to its peers). Defaults to the node's internet address; if you're setting up a LAN test net, you'll want to set this to the LAN IP (e.g. 192.168.0.10 or something similar).

`-r <ip>` Specify the remote host's IP address on which to connect (required if you want to connect).

`-p <port>` Specify the remote host's port on which to connect (default: 30303).

`-a <hex address>` Specify the coinbase address for this node. If it mines a block, it's this address that gets the reward!

`-s <hex secret>` Specify the secret key for this node (the address defaults to this).

`-d <path>` Specify the database path for this node. Two nodes cannot use the same database. Defaults to $(HOME)/.ethereum.

`-m on|off` Specify whether the node should mine or not.

`-v 0-9` Specify the verbosity level of the node. 0 is quiet.

`-x <quantity>` Specify how many peers this node should ideally be connected to.

`-o full|peer` Specify whether this node should be a full node or just a peer server.

### Starting a Peer Server

```
/path/to/eth -m off -o peer -u <public
```