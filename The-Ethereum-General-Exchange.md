### API

Placing an order is conducted with `new`. In addition to the method-tag, it takes 4 x word arguments, so its protocol is:

```
"new"
offer-currency-address
offer-value
want-currency-address
want-value
```

If either of `offer-currency-address` or `want-currency-address` are `0`, then the corresponding currency is assumed to be ETH. In the case of the offer currency being ETH, the `offer-value` is ignored and the `callvalue` is used instead. If it is not ETH, then a call is immediately made into the contract to secure the funds (if this fails for whatever reason, the operation will be aborted).

The currency contracts must conform to the Ethereum MetaCoin API, in particular the `send` API:

```
"send"
to-address
value
[from-address]
```

where `from-address` is an optional argument; if left out, it is assumed to the the `caller` address.


