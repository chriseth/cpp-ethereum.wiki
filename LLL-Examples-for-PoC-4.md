### Bank

A very simple bank. You can send ether in a transaction to load your account with funds. Withdraw your ether by specifying a 32-byte data argument of the amount to withdraw. Withdraw to a different account by specifying a second data argument with the account.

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

### Name Registrar
A simple name registeration service. Names (represented as 32-byte values whose left-most bytes store an ASCII string) are stored in the address space of the contract leading to the (160-bit ethereum) address of the name's owner.
The owner addresses are similarly stored in the contract's address space with a value leading back to the  name.

```
;; If there's at least one argument
(if (calldatasize)
  (seq
    ;; Stop if the first arg (name) has already been registered.
    (when (sload (calldataload 0)) (stop))

    ;; Store sender at name, and name at sender.
    (when (sload (caller)) (sstore (sload (caller)) 0))
    (sstore (calldataload 0) (caller))
    (sstore (caller) (calldataload 0))
    (stop)
  )

  ;; No arguments - either deregister or suicide (if it's from owner's address).
  (seq
    ;; Suicide if it's from owner's address.
    (when (= (caller) (0x69))  (suicide (caller)) )

    ;; Otherwise, just deregister any name sender has, if they are registered.
    (when (sload (caller)) (seq
      (sstore (sload (caller)) 0)
      (sstore (caller) 0)
    ))
    (stop)
  )
)
(seq
  (sstore (address) "NameReg")
  (sstore "NameReg" (address))
  (0x69 (caller))
)
```

### Splitter
Simple cash splitter; splits the value sent amongst each of the addresses given as data items.
```
(seq
  ;; Set @0 to the number of receivers.
  (mstore 0 (/ (calldatasize) 20))

  ;; Set @32 as the value to be paid out to each address.
  (mstore 32 (/ (callvalue) (mload 0)))

  ;; Cycle through each address with @64 being the index.
  (mstore 64 0)                    ; Initialise @64.
  (for (< (mload 64) (mload 0))   ; Exit once @64 hits the argument count.
    (seq
      ;; Send to 'i'th argument (assuming it's an address).
      (call (calldataload (* (mload 64) 20)) (mload 32) 0 0 0 0 0)

      (mstore 64 (+ (mload 64) 1))      ; Increment @64.
    )
  )
)
```

### Key-value publisher

```
(when (= (caller) (0x69))
    (for (< (mload 0) (calldatasize)) (seq
      (sstore
        (calldataload (mload 0))
        (calldataload (+ (mload 0) 32))
      )
      (mstore 0 (+ (mload 0) 64))
    ))
)
(0x69 (caller))
```