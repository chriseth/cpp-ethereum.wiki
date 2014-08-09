To make your ÐApp work with on Ethereum, you'll need to know about the Ethereum Javascript bindings, or, if you like, magic Javascript objects. These are still pretty simple for PoC-6, rest assured, they'll become nicer as time goes on. In the meantime, bear with us.

There is currently only one such object; the `eth` object.

### Parameters

Parameters are, in general, strings which are interpreted according to the required type. When converting between integers and hashes/byte-arrays, it is interpreted as a big-endian as is standard for Ethereum. The following forms are allowed; they are all interpreted in the same way:

* `"ABC"`
* `"0x414243"`
* `"4276803"`

In each case, they are interpreted as the number 4276803. They can each be converted between with the three calls placed on the protocol of the string object. Respectively, there are `bin()`, `unbin()` and `dec()`. 

When dealing with binary byte-arrays, they may of course be sensibly concatenated with the `+` operator as is normal for strings.

In general, Strings also have a number of additional methods to help with conversion and alignment when switching between addresses, 256-bit integers and free-form byte-arrays for transaction data:

* `bin()`: Converts the string from either hex or decimal to binary format.
* `unbin()`: Converts the string from binary format to hex format.
* `dec()`: Converts the string from hex format (or, if it doesn't begin `0x` from binary format) to decimal format.
* `pad(a, b)`: Converts the string from either hex or decimal (depending on the `0x` prefix's existance) to binary format (ready for data parameters) and then pads with zeroes on the left size until it is of width `a`. Then pads with zeroes on the right side until it has grown to size `b`. If `b` is less that the width of the string, it is resized accordingly.
* `pad(l)`: Converts the string from either hex or decimal (depending on the `0x` prefix's existance) to binary format (ready for data parameters) and pads with zeroes until it is of width `l`. Will pad to the left if the original string is numeric, or to the right if binary. If `l` is less than the width of the string, it is resized accordingly.
* `unpad()`: Converts the string from binary format to hex format, first removing any zeroes from the right side.

### eth

**Properties**: For each such item, there is also an asynchronous method, taking a parameter of the callback function, itself taking a single parameter of the property's return value and of the same name but prefixed with get and recapitalised, e.g. `getCoinbase(_fn)`.

* `coinbase` Returns the coinbase address of the client.
* `isListening` Returns true if and only if the client is actively listening for network connections.
* `isMining` Returns true if and only if the client is actively mining new blocks.
* `gasPrice` Returns the special 256-bit number equal to the hard-coded testnet price of gas.
* `key` Returns the special key-pair object corresponding to the preferred account owned by the client.
* `keys` Returns a list of the special key-pair objects corresponding to all accounts owned by the client.
* `peerCount` Returns the number of peers currently connected to the client.
* `defaultBlock` The default block number/age to use when querying state. When positive this is a block number, when 0 or negative it is a block age. -1 therefore means the most recently mined block, 0 means the block being currently mined (i.e. to include pending transactions). Defaults to -1.

**Synchronous Getters**: For each such item, there is also an asynchronous method, taking an additional parameter of the callback function, itself taking a single parameter of the synchronous method's return value and of the same name but prefixed with get and recapitalised, e.g. `getBalanceAt(_a, _fn)`.

* `balanceAt(_a)` Returns the balance of the account of address given by the address `_a`.
* `stateAt(_a, _x)` Returns the value in storage at position given by the number `_x` of the account of address given by the address `_a`.
* `countAt(_a)` Returns the number of transactions send from the account of address given by `_a`.
* `codeAt(_a)` Returns true if the account of address given by `_a` is a contract-account.

The block number you wish to query can be given either as an extra parameter (or age if less than 1: you may use 0 to include pending transactions, use -1 to include only mined transactions &c.), or alternatively, you may use these without the extra parameter, in which case the state at the end of the most recently mined block will be used. This can be altered with the `defaultBlock` property.

**Transactions**

* `create(_sec, _xEndowment, _bCode, _xGas, _xGasPrice, _fn)` Creates a new contract-creation transaction, given parameters:
  * `_sec`, the secret-key for the sender;
  * `_xEndowment`, the number equal to the contract's endowment;
  * `_bCode`, the byte-array EVM-bytecode for the initialisation of the contract;
  * `_xGas`, the number equal to the amount of gas to purchase for the transaction (unused gas is refunded); and
  * `_xGasPrice`, the number equal to the price of gas for this transaction.
  * `_fn`, the callback function, called on completion of the transaction with a single argument; the address of the new account.

* `transact(_a, _f)` Creates a new message-call transaction:

* `call(_a, _f)` Creates a new message-call transaction:

* `transact(_sec, _xValue, _aDest, _bData, _xGas, _xGasPrice, _fn)` Creates a new message-call transaction, given parameters:
  * `_sec`, the secret-key for the sender;
  * `_xValue`, the value transferred for the transaction (in Wei);
  * `_aDest`, the address representing the destination address of the message;
  * `_bData`, the byte array containing the associated data of the message;
  * `_xGas`, the amount of gas to purchase for the transaction (unused gas is refunded); and
  * `_xGasPrice`, the price of gas for this transaction.
  * `_fn`, the callback function, called on completion of the transaction.

**Watches and Message Filtering** Past messages may be filtered and their attributes inspected, and future messages (and the changes they implicitly bring) may be notified of.

* `messages(_filter)`: Returns the list of messages in Ethereum matching the given `_filter`. The filter is an object including fields:
  * `earliest`: The number of the earliest block (-1 may be given to mean the most recent, currently mining, block).
  * `latest`: The number of the latest block (-1 may be given to mean the most recent, currently mining, block).
  * `max`: The maximum number of messages to return.
  * `skip`: The number of messages to skip before the list is constructed. May be used with `max` to paginate messages into multiple calls.
  * `from`: Either an address or a list of addresses to restrict messages by requiring them to be made from a particular account.
  * `to`: Either an address or a list of addresses to restrict messages by requiring them to be made to a particular account.
  * `altered`: Either an address, or an address/location object, or a mixed list of such values, to restrict messages by requiring them to have made an alteration, respectively either to an account, a particular contract's storage location, or one of a number of these. An address/location object is an object that contains two fields:
    * `id`: The address of the contract.
    * `at`: The location of a point in contract's storage.
  * Returns a list of past message objects; each includes the following fields:
    * `from`: The sender address of the message.
    * `to`: The recipient address of the message (or '' if it was a contract-creation message).
    * `input`: The input data to the message (the initialisation code if it was a contract-creation message).
    * `output`: The output data of the message (the body code if it was a contract-creation message).
    * `path`: The call-path of the message. The first entry is the transaction index into the block. The second, if there is one, is the index of the message within the transaction, and so on.
    * `origin`: The original sender of the transaction.
    * `timestamp`: The timestamp of the block in which the message takes place.
    * `coinbase`: The coinbase of the block in which the message takes place.
    * `block`: The hash of the block in which the message takes place.
    * `number`: The number of the block in which the message takes place.
* `watch(_filter)`: Creates a watch object to notify when the state changes in a particular way, given by `_filter` (as defined in above). Returns a watch object with the following methods:
  * `changed(_f)`: Installs a handler, `_f`, which is called when the state changes due to messages that fit `_filter`.
  * `messages`: Returns the messages that fit `_filter`.
  * `uninstall`: Uninstalls the watch. Should always be called once it is done with.
* `watchChain()`: Creates a watch object to notify when the blockchain changes. Returns a watch object with the following methods:
  * `changed(_f)`: Installs a handler, `_f`, which is called when the state changes due to messages that fit `_filter`.
  * `uninstall`: Uninstalls the watch. Should always be called once it is done with.
* `watchPending()`: Creates a watch object to notify when the set of pending transactions changes. Returns a watch object with the following methods:
  * `changed(_f)`: Installs a handler, `_f`, which is called when the state changes due to messages that fit `_filter`.
  * `uninstall`: Uninstalls the watch. Should always be called once it is done with.

**Misc**

* `secretToAddress(_a)`: Determines the address from the secret key `_a`.
* `lll(_s)`: Compiles the LLL source code `_s` and returns the binary output.

## Example

A simple HTML snippet that will display the user's primary account balance of Ether:
```html
<div>You have <span id="ether">?</span>.</div>
<script>
eth.watch({altered: eth.secretToAddress(eth.key)}).changed(function() {
    document.getElementById("ether").innerText = eth.balanceAt(eth.secretToAddress(eth.key))
});
</script>
```

To test it, just put `<html><body>` before it and `</body></html>` after, then save the file. Load it in AlethZero PoC-6 and point the URL to file:///WHEREVER_YOU_SAVED_IT

Job done. Now go create.