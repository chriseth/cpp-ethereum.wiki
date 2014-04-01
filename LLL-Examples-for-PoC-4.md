### Bank

A very simple bank. You can send ether in a transaction to load your account with funds along with 20 gas. Withdraw your ether by specifying a data argument with the amount to withdraw (and attach an extra 125 gas). Withdraw to a different account by specifying a second data argument with the account.

```
    (if (>= (sload (caller)) (calldataload 0))
      ;; Withdrawal:
      (seq
        ;; Subtract the value from the balance of the account
        (sstore (caller) (- (sload (caller)) (calldataload 0)))
        ;; Transfer the funds either to...
        (if (<= (calldatasize) 32)
          (call (caller) (calldataload 0) 0 0 0 0 0)  ; ...the sender...
          (call (calldataload 32) (calldataload 0) 0 0 0 0 0)  ; ...or the supplied account.
        )
      )
      ;; Deposit; just increase the account balance by that amount.
      (sstore (caller) (+ (sload (caller)) (callvalue)))
    )
```

### Splitter
Simple cash splitter; splits the value sent amongst each of the addresses given as data items.
```
(seq
  ;; Set @0 to the number of receivers.
  (mstore 0 (/ calldatasize 20))

  ;; Set @1 as the value to be paid out to each address.
  (mstore 1 (/ (- (callvalue) (mload 0))))

  ;; Cycle through each address with @2 being the index.
  (mstore 2 0)                    ; Initialise @2.
  (for (< (mload 2) (mload 0))   ; Exit once @2 hits the argument count.
    (seq
      ;; Send to 'i'th argument (assuming it's an address).
      (call (calldata (* (mload 2) 20)) (mload 1) 0 0 0 0 0)

      (mstore 2 (+ (mload 2) 1))      ; Increment @2.
    )
  )
)
```