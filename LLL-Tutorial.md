### Writing a Contract in LLL

We're going to use PoC-3 build of AlethZero to write a simple contract in LLL, the Low-level Lisp-like Language. We'll assume you have a decent supply of ether to pay for this contract to be created. If you don't have so much, then you should mine for a little while to build up your supply.

First thing to creating a contract is to make sure the _To_ field of the _Transact_ pane is empty, in order that you get a grayed-out _(Create Contract)_ in the box. We'll endow no cash into the contract, so we'll put a zero into the _Value_ box.

The _Data_ box (i.e. of the two, the top box) contains our contract's source code; the lower box contains the assembly-language corresponding to that source code - when you alter the source code, you can immediately see the assembly changing.

With the transaction otherwise set up we're ready to actually author it. For this example, we'll make a simple bank. We want people to be able to deposit ether with the contract and be able to withdraw that ether at some time later.

We're going to need to execute several 'steps' in a sequence (much like in a normal programming language). To do this in LLL, we use the `seq` operation. In LLL, all operations take the form of an open-parenthesis (i.e. `(`), the operator (`seq` in our case), any expressions (here we've yet to decide what these are), and ended by a close-parenthesis (`)`).

So we begin with:

```
(seq
)
```

This does nothing, of course, since we haven't described yet which steps we must execute. When an Ethereum contract executes in the Ethereum virtual machine (EVM), you get a grace period of 16 execution cycles free from fees. This is so you can check whether the transaction sender has sent you enough ether for you to bother running the contract into the fee-paying portion or not.

So the first step will be to check that the transaction value, `(txvalue)`, is greater than or equal to the minimum cost of running this contract, twenty times the base fee, `(basefee)`. As such our program becomes:

```
(seq
  (unless (>= (txvalue) (* 20 (basefee))) (stop))
)
```

Once you've typed this in you'll notice assembly code filling up the lower box. We're on our way!

To make the decision over whether to stop early, we use the `unless` operator. This takes two operands; firstly an expression for the 'condition', and secondly an expression for the 'body', the latter to be evaluated only if the condition evaluates to zero.

In this case, our body is the `stop` operation, which unsurprisingly, immediately halts all execution of the contract. Our condition is a `>=` operation, and as such only evaluates to one if the first argument to that operation (`(txvalue)`, the value of all the ether bundled with the transaction) is greater than or equal to the second argument (`(* 20 (basefee))`, twenty times the basefee for transaction execution).

We might read the line as "unless _txvalue_ is greater than or equal to 20 times the _basefee_ then stop".

Right, so we've checked that they've given us at least twenty times the basefee, so the next thing to do is to handle the deposit. Because our memory is (theoretically) 2^256 entries large (each entry able to store a 256 bits worth of data), we can just use it as a massive associative array for our addresses, storing each address's account balance at that place in memory.

So, to handle deposits, we'll increment the value in our memory corresponding to the transaction sender's address by the amount that they've given us less the cost of transacting with this contract, 20 times the _basefee_:

```
(seq
  (unless (>= (txvalue) (* 20 (basefee))) (stop))
  (sstore
    (txsender)
    (+
      (sload (txsender))
      (- (txvalue) (* 20 (basefee)))
    )
  )
)
```

So here we subtract our price from the transaction's value, add it to whatever was in the transaction sender's slot before (`(sload (txsender))`; "load the value from storage at the location given by the transaction sender's hash") and stores the resultant amount back at the same position (`(sstore ...`).

So that works fine for depositing ether, but it's a pretty rubbish bank that doesn't let you withdraw from your account! So how can we do that? The trick is to use the transaction data (`txdatan` and `txdata` operators) to determine if there's any additional data and, if so, withdraw the amount given from the account. Of course, we'll have to check that they have at least that amount in their account first!

The first thing to do is to check whether it's purely a depositing transaction or whether they want to issue a withdrawal. For this we use the `txdatan` to see how many data items were bundled with the transaction; if it's zero then it's just a deposit, however if there's (at least) one, then we've been issued a withdrawal, too:

```
(seq
  (unless (>= (txvalue) (* 20 (basefee))) (stop))
  (if (txdatan)
    (seq
      ;; TODO: Withdraw
    )
    ;; Else... Deposit
    (sstore (txsender) (+ (sload (txsender)) (- (txvalue) (* 20 (basefee))) ) )
  )
)
```

You'll notice we added a few comments. There is also the `if` operation that evaluates the second operand if the first is non-zero otherwise the third. You might put an imaginary "else" between the second and third operands.

Now we have to implement the withdraw portion. To conduct a withdrawal, two things need to happen: subtract the withdrawal amount from the account balance and make a transaction to bestow the funds back to the sender.

The first is easy enough: we use the `txdata` operator to get the first data item of the transaction (`(txdata 0)`) and then just `sstore`, `sload` and `txsender` as for depositing.

The second is quite easy, too. We use the `mktx` operator to make a new transaction that delivers the required amount of ether (`(txdata 0)`; the first data item to the transaction) to the sender's account (`(txsender)`): `(mktx (txsender) (txdata 0) 0)`. The final `0` is the number of data items for the transaction; none.

So we end up with:

```
(seq
  (unless (>= (txvalue) (* 20 (basefee))) (stop))
  (if (txdatan)
    ;; At least one data item... Withdraw
    (seq
      (sstore (txsender) (- (sload (txsender)) (txdata 0)))
      (mktx (txsender) (txdata 0) 0)
    )
    ;; Else... Deposit
    (sstore (txsender) (+ (sload (txsender)) (- (txvalue) (* 20 (basefee))) ) )
  )
)
```

### Checks and Balances



### Final Touches

The only issue is that we're also storing the program in the lower portion of the memory (approximately the first 256 entries) and we don't want to stomp on our program in the unlikely event of someone with an address evaluating to a number less than 256 depositing cash with us.

So there are two ways around this. This first is to issue a check and stop if anyone sends from such a problematic address. The second is to simply add a sufficient value onto each address to guarantee they're higher than the last point in memory that we'll use.