### API

5 x word arguments:
```
'new'
offer-currency-address
offer-value
want-currency-address
want-value
```

If either of `offer-currency-address` or `want-currency-address` are `0`, then the corresponding currency is assumed to be ETH. In the case of `offer-currency-address` being ETH, the `offer-value` is ignored and the `callvalue` is used instead.

