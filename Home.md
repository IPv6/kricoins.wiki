Welcome to the kricoins wiki!

KriCoins is the first crypto-currency coin based on proof-of-prediction scheme with infinite (but uniformly distributed over time and miners) emission
Kri is short name of "Kristallum"
Written in Java, supports javascript scripting (including redeem scripts)
[Vocabular]

***
- proof-of-prediction. используется история правок википедии, рисентчанжес апи/патруль. дает гарантию что блок не был сгенерен раньше срока
- за использование ресурсов википедии раз в год 1 месяц офицклиент показывает плашку доната на redeemScript.
- скрипт проверяет наличие подстроки (ключа переводящего) на определенной странице википедии и раз в год на неделю дает возможность "снять" деньги
- скрипт-адреса. при снятии дается полный b64-текст (Javascript без циклов и с лимитом инструкций/памяти). проверки дат, ключей, наличия текста на сайте по адресу (деанонимизация?)
- локтаймы должны включать хеш привязки ко времени
- средний майн - 100+средняя комиссия блоков (сегодня-локпериод). комиссии сгорают. майнеры-скороспелки идут лесом, работа в долгую окупается
- намайненное нужно использовать в течении года (перевести с майн-хедера), чтобы не было стимула укапываться в вечность
- википедия: локальный кеш, малая нагрузка
- блоки привязываются к каждым 100сек (два нуля на конце стампа), последняя правка дает тайм-хэш
- привязка ко времени должна давать гарантию равномерности эмиссии. гарантии что нельзя предрасчитать суперблок и отложить
- при чейнинге между блоками - минимальный шаг между блок-мерами. при сравнении двух чейнов - выбирается с минимальной блок-мерой (длинную цепь с минимальной разнице трудней сгенерить)
- тайм-хеш при вычислении меры. адрес майнера и сумма майнинга при вычислении меры. гарантия что мощный майнер физически не может сделать полный перебор (завязан на свои адреса), у микро-майнеров всегда есть шанс
- с транзакцией идет метадата. все что выше 140 байт должно оплачиваться как 1 кри-цент за 1 байт

- json-формат транзакций, в массиве по индексу, хешируется текстовое представление. обязательно версия, +комиссия за параметры размера выше нормы
- инфо-транзакции, которые можно выкинуть из блокчейна спустя какое-то время. мессаги, и тп
- вирусные транзакции, которые блочатся на уровне сети (маркеры вирусов и тп) -> b64 при передаче user-defined значений
- brain wallet, как в NXT: login..password. пока в блокчейне нет транзакций - пароль не установлен, после первой транзакции вход под левым паролем запрещен
- BigNumber для флоатов, без привязки к "железной" математике

- плюсы: невозможно "купить сеть". награда распределяется равномерно, уменьшает интерес - но снижает риск "захвата" сети. плюс любой может присоединиться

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

исходники:
- java wallet https://www.github.com/bitcoinj/bitcoinj
- javascript in java http://mail.openjdk.java.net/pipermail/nashorn-dev/2013-September/002010.html