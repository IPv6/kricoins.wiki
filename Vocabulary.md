Borrowed from Bitcoins and NXT heavily

- 1 kri-cent = 0.01 kri, 1 kc (1 кц из Кин-Дза-Дзы)
- wId (wallet pubhash), redeemWid (script pubhash)
- brainWallet
- dataBlob
- txId, blockId, blobId
- inputId (<txId>_i<num>), outputId (<txId>_o<num>)
- blockShed, blockChain, blockSpawner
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

- miningLoot: limitTxPerBlock*0.5 = 200 kri
- timeHashResolution: 300 сек (5 минут)
- clientWhitelistedSites: Wikipedia, Facebook, Twitter, G+, Tumblr, эти сайты хорошо/предсказуемо умеют работать с безопасностью и другими факторами
- clientUtxTolerance: 1 день, транзакции старше дня отбрасываются
- limitTxMinComission: 1 kc (0.01 kri)
- limitMaxScriptSize: 1000b
- limitMaxTxSize: 1000b
- limitTxPerBlock: 400