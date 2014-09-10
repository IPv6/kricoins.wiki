- намайненное нельзя потратить раньше чем 100 блоков
- merkle/merkle root, rawtransaction https://bitcoin.org/en/developer-reference#raw-transaction-format
- заголовки блоков разделены потому что 
For example, to verify transaction D was added to the block, an SPV client only needs a copy of the C, AB, and EEEE hashes in addition to the Merkle root; the client doesn’t need to know anything about any of the other transactions. If the five transactions in this block were all at the maximum size, downloading the entire block would require over 500,000 bytes—but downloading three hashes plus the block header requires only 140 bytes.
- версия транзакции
Each transaction is prefixed by a four-byte transaction version number which tells Bitcoin peers and miners which set of rules to use to validate it. This lets developers create new rules for future transactions without invalidating previous transactions

- публичные ключи берутся из приватных
Standard Bitcoin private keys are 256 bits of random data. A copy of that data is deterministically transformed into a public key. Because the transformation can be reliably repeated later, the public key does not need to be stored.

затем публичный еще и хешируется
Bob provides the pubkey hash to Alice. Pubkey hashes are almost always sent encoded as Bitcoin addresses, which are base58-encoded strings containing an address version number, the hash, and an error-detection checksum to catch typos. The address can be transmitted through any medium, including one-way mediums which prevent the spender from communicating with the receiver, and it can be further encoded into another format, such as a QR code containing a bitcoin: URI.

- Адреса, paymentRequest address, "give refund-to addresses an implicit expiration date so users and software don’t need to worry about payments being sent to addresses which are no longer monitored"

биткоин транзакции:
- генерят Unspent Transaction Output (UTXO)
- кроме передачи на заданный адрес есть трата если предоставлено min X ключей (мультиподпись) из набора Y
- стамп раньше которого нельзя потратить
- transaction must be smaller than 100,000 bytes. Each of the transaction’s inputs must be smaller than 500 bytes. That’s large enough to allow 3-of-3 multisig transactions in P2SH
- Locktime allows signers to create time-locked transactions which will only become valid in the future, giving the signers a chance to change their minds.
If any of the signers change their mind, they can create a new non-locktime transaction. The new transaction will use, as one of its inputs, one of the same outputs which was used as an input to the locktime transaction. This makes the locktime transaction invalid if the new transaction is added to the block chain before the time lock expires.
- redeemScript. все шлется на хэш скрипта, с которого потом могут потратить "доверенные" если условия позхволят

ноды:
- In order to maintain a connection with a peer, nodes by default will send a message to peers before 30 minutes of inactivity. If 90 minutes pass without a message being received by a peer, the client will assume that connection has closed.
- mechanisms are in place to punish misbehaving peers who take up bandwidth and computing resources by sending false information. If a peer gets a banscore above the -banscore=<n> threshold, he will be banned for the number of seconds defined by -bantime=<n>, which is 86,400 by default (24 hours).
- In case of a bug or attack, the Bitcoin Core developers provide a Bitcoin alert service with an RSS. These messages are aggressively broadcast using the alert message, being sent to each peer upon connect for the duration of the alert. These messages are signed by a specific ECDSA private key that only a small number of developers control.

сейчас:
- 70000 транзакций/день 3023/час
- 164,549 активных клиентов/день
- блокчейн 26.71 GB
- Terahashs/s 179133.91
- Nodes all/active 48340 / 6524

***
исходники:
- java wallet https://www.github.com/bitcoinj/bitcoinj
- javascript in java http://mail.openjdk.java.net/pipermail/nashorn-dev/2013-September/002010.html
- nxt https://bitbucket.org/JeanLucPicard/nxt/src
- ethereum https://github.com/ethereum/ethereumj

***
Проблема 51% attack (miner51) - old

 1) Мощность майнера не играет роли, считаем что каждый майнер обладает абсолютными выч. ресурсами (ну только хэши ломать пока не может). Соотсветсвенно есть вычисляемые параметры, которыми можно "купить" блок в зависимости от объемов kri в блоках. Так как kri накапливаются в системе постепенно - процесс контролируемый

 2) способ решения конфликтов blockChain гарантирует сходимость к единственному варианту у всех пиров. Это по совместительству будет ветвь, которой придерживаются как минимум "самые сильные" на текущий момент майнеры

 3) в биткоине miner51 может регулярно всех обсчитывать контролируя скорость генерации блоков например. кроме того, из-за перерасчета "мощности" сети каждые 2 недели - в биткоине miner51 может две недели действовать значительно более вольготно (может заранее спланировать и уложить перерасчет сети в свою пользу). С kri такое не пройдет, от "мощности" пересчета принципиальные вещи не зависят. Но даже без учета остальных факторов, чтобы "обогнать" сеть, miner51 должен успевать переиграть текущие блоки по эффективности быстрее, чем за timeHashResolution. Каждый перерасчет должен занять не меньше чем было потрачено на текущую "принятую" ветку в каждом блоке, так как изменение ранних блоков "инвалидирует" все последующие. с ростом сложности каждый майнер, желающий fork-нуть blockChain в свою пользу - должен стабильно обыгрывать по эффективности всех предыдущих расчетчиков, включая и самого себя и других evilminer-ов.
