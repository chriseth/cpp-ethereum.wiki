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

To make the decision over whether to stop early, we use the `unless` operator. This takes two operands; firstly an expression for the 'condition', and secondly an expression for the 'body', the latter to be evaluated only if the condition evaluates to zero.

In this case, our body is the `stop` operation, which unsurprisingly, immediately halts all execution of the contract. Our condition is a `>=` operation, and as such only evaluates to one if the first argument to that operation (`(txvalue)`, the value of all the ether bundled with the transaction) is greater than or equal to the second argument (`(* 20 (basefee))`, twenty times the basefee for transaction execution).

We might read the line as "unless _txvalue_ is greater than or equal to 20 times the _basefee_ then stop".

Once you've typed this in you'll notice assembly code filling up the lower box.

