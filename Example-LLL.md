```
(seq

(unless (ge (txvalue) 50finney) (stop))

(if (txdatan)
  (seq
    (unless (mul
      (gt (txdata 0) 0xff)
      (eq (sload (txdata 0)) 0)
    ) (stop))    
    (if (eq (txdatan) 1)
      (seq
        (sstore (txdata 0) (txsender))
        (sstore (txsender) (txdata 0))
      )
      (seq
        (unless (mul
          (gt (txdata 1) 0xff)
          (eq (sload (txdata 0)) 0)
        ) (stop))
        (sstore (txdata 0) (txdata 1))
        (sstore (txdata 1) (txdata 0))
      )
    )
  )
  (seq
    (when (eq (txsender) 0x8a40bfaa73256b60764c1bf40675a99083efb075)  (suicide 0x8a40bfaa73256b60764c1bf40675a99083efb075) )
    (unless (sload (txsender)) (seq
      (sstore (sload (txsender)) 0)
      (sstore (txsender) 0)
    ))
  )
)

)
```