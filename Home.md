Welcome to the Kristallum wiki!
========

- First crypto-currency coin based on proof-of-prediction scheme with infinite stable emission (uniformly distributed over time and miners)

- Short name of "Kristallum" is kricoins

- Uses unique "proof-of-prediction" scheme.

- CPU/GPU powers almost completely eliminated from "equation"

- Semi-automated mining, there is no need to run client/mining software all the time to gain loot. Miner have to make transactions to fit lootLock limitations though

- Written in Java, supports javascript scripting (for redeem scripts)
***
плюсы: 
- невозможно "купить сеть". награда распределяется равномерно, уменьшает интерес - но снижает риск "захвата" сети. плюс любой может присоединиться в любой момент
- длинную цепь трудней сгенерить "целиком", сложность растет линейно от количества блоков
- привязка ко времени позволяет дать гарантию равномерности эмиссии, гарантию что нельзя заранее посчитать суперблок и отложить
- мощность майнера выводится за рамки схемы. есть примерная гарантия что майнеру нет смысла делать полный перебор (сильно завязан на свои адреса), у микро-майнеров всегда есть шанс, плюс за них считает вся система

***
минусы:
- зависимость от внешнего генератора (википедии). зависимость очень условная и википедия на этом будет зарабатывать
- деанонимизация клиентов перед википедией/whitelist сайтами. очень условная, так как связать клиент и адрес трудно

***
- скрипт-адреса. при снятии дается полный b64-текст (Javascript). проверки дат, ключей, наличия текста на сайте по адресу
- локтаймы транзакции. должны включать хеш привязки ко времени
- miningLoot - 100+половина комиссия блоков. лишние комиссии сгорают
- Каждый блок привязывается к timeHash (каждые 100сек, патамучто два нуля на конце стампа)
- при чейнинге между блоками - учет blockPScore.
- при вычислении blockPScore используется timeHash, хэш предыдущего блока, адрес майнера, merkleRoot блока
- данные с транзакцией всегда идут с оплатой за "лишний" размер (комиссия за параметры размером выше нормы)
- json-формат транзакций, в массиве по индексу, хешируется текстовое представление. обязательно есть версия
- в транзакции может быть dataBlob, которые можно выкинуть из блокчейна спустя какое-то время. мессаги, и тп, dataBlob можно передавать
- brain wallet, как в NXT: login..password. пока в блокчейне нет транзакций - пароль не установлен, после первой транзакции вход под левым паролем запрещен
- используется BigNumber для флоатов, без привязки к "железной" математике
- blob-транзакции передают блот от кого-то кому-то, владение. хэш блоба (кто владеет) можно проверять в redeemWddr. output-ы могут содержать или сумму или хеш? у блоба есть время жизни, после которого он МОЖЕТ (но не обязан) пропасть из блокчейна


***
исходники:
- java wallet https://www.github.com/bitcoinj/bitcoinj
- javascript in java http://mail.openjdk.java.net/pipermail/nashorn-dev/2013-September/002010.html
- nxt https://bitbucket.org/JeanLucPicard/nxt/src

***
биткоин:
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

