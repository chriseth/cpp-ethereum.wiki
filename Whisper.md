# Whisper

### Use case

DApps that need to publish small amounts of information to each other and have the publication last some substantial amount of time. For example, a currency exchange DApp may use it to record an offer to sell some currency at a particular rate on an exchange.

DApps that need to signal to each other in order to ultimately collaborate on a transaction. For example, a currency exchange DApp may use it to record an offer to sell some currency at a particular rate on an exchange. 

Think transactions, but without the eventual archival or automated execution & state change.

### Specs

In general, low-level, low-bandwidth, dark communications.

* Low-latency, 1-1 or 1-N signalling messages.
* High latency, high TTL 1-* publication messages.

Messages less than 64K bytes, typically not much larger than 1K.

### Comparisons

* 0MQ: A distributed messaging system, no inherant privacy safeguards.
* Bitmessage: Similar in the basic approach of P2P network exchanging messages with baseline PKI for dark comms. Higher-level (e-mail replacement, only "several thousand/day", larger mails), fixed TLL and no hinting to optimise for throughput. Unclear incentivisation.
* TeleHash: 
