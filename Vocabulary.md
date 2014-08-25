Borrowed from Bitcoins and NXT heavily

- 1 kri-cent = 0.01 kri, 1 kc (1 кц из Кин-Дза-Дзы)
- wId (wallet pubhash), redeemWid (script pubhash)
- brainWallet
- dataBlob
- txId, blockId, blobId
- inputId (<txId>_i<num>), outputId (<txId>_o<num>)
- blockShed, blockChain
- txSpawner, txSignLock, txUStamp, txComission, txScript (nativeScript)
- blockPScore (block prediction score), blockNonce, blockComission, blockUStamp
- merkleRoot
- orfaned blockSheds
- Unspent Transaction Output (UTXO)
- utx (uncofirmed tx)
- timeHash, thNext, thNowTop
- mining, miners, heavy miner, micro miner, locked loot
- miningLoot
- clientSpvMode
- clientTrustedPeers

***
Constants

- timeHashResolution: 300 сек (5 минут)
- lootLock:  1 день сверху (намайненное можно использовать в транзакции) и 1 месяц с низу (если за месяц miningLoot не использовали - то уже и нельзя)
- clientWhitelistedSites: Wikipedia, Facebook, Twitter, G+, Tumblr, эти сайты хорошо/предсказуемо умеют работать с безопасностью и другими факторами
- clientUtxTolerance: 1 день, транзакции старше дня отбрасываются
- blockMinMine: 100 kri