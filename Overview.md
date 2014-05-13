The library code exists as 3 separate projects:

- **libethcore** Shared, core components to the Ethereum and (potentially) other related projects. Includes RLP and the Merkle Patricia tree.
- **libethereum** The complete implementation of an Ethereum node. Includes the State and BlockChain classes.
- **libqethereum** Classes to provide Qt Javascript and QML bindings to the Ethereum API.

In addition to these libraries, a set of third-party libraries are also distributed alongside the core libraries including:

- **secp256k1** An implementation of the SECP 256k1 ECDSA signing algorithm.
- **json_spirit** A C++ JSON parser written for Boost's Spirit library.
- **boost/process** A boost-aligned, unofficial library for process management. Used to spawn the serpent compiler.

The core executable projects within cpp-ethereum are four:

- **eth** A command-line Ethereum server and shell able to be a full-node on the Ethereum network.
- **alethzero** A Qt-based all-encompassing GUI for interacting with Ethereum.
- **test** A set of unit tests for the Ethereum libraries.
- **walleth** An optimised QML-based UI for Ethereum. Currently unmaintained.
- **neth** An NCurses-based command line UI for Ethereum.

There are additional support directories:
- **windows** For building in MSVC.
- **docker** For building using docker.
- **serpent** The serpent compiler, potentially called from AlethZero.
