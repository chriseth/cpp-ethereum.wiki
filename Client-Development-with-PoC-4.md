This document serves as a quick guide to doing client development on the Ethereum C++ PoC-4 codebase. It is for those who wish to interface to the PoC-4 testnet for the purposes of submitting transactions, mining blocks and querying state. Ethereum is still in the very early stages of development and as such the code and protocol and API is changing speedily and in significant ways. In short, here be dragons.

### Basics

To utilise the Ethereum network for your application you must create a new Ethereum client. Though a non-trivial undertaking, it is fairly streamlined. As of PoC-4 there is no "node server", JSON-RPC interface or other such multiplexing mechanism.

The Ethereum library, libethereum, gives you all the APIs you need to develop a new Ethereum client, however for ease of development, a single class is provided in order to streamline your path to a useful client, called, surprisingly enough, `Client`. Find the header at libethereum/Client.h.

### Client class overview

The client class provides you with the ability to become a peer on the Ethereum network (via `startNetwork()` and `connect()` methods), to mine blocks (`startMine()`, though if you're just wanting to transact and query state you can ignore this), to transact (the `transact()` methods) and to query the state (the `state()`, `postState()` and `blockChain()` methods).

The basic usage of the Client class involves first creating an instance:

```
eth::Client client("My App", Address(), "./MyApp");
```

This creates a client `client` whose network ID is "My App" and which stores the various disk-backed databases in the directory "./MyApp" (relative to the working directory of the application). If the client does any mining, any proceeds will be wasted since our "coinbase" address (the place to which all the proceeds go) is the null address, `Address()`.

Creating this instance initialises the databases (if they don't already exist), but does little else. We're not on the network yet! To connect to the network, we use `startNetwork()`:

```
client.startNetwork(30303, "54.72.31.55", 30303, eth::NodeMode::Full, 5, "", true);