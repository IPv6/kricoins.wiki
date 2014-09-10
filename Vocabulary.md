Borrowed from Bitcoins and NXT heavily

- 1 kri-cent = 0.01 kri, 1 kc (1 кц из Кин-Дза-Дзы)
- wId (wallet pubhash), redeemWid (script pubhash)
- brainWallet
- dataBlob
- txId, blockId, blobId
- inputId (< txId >_i< num >), outputId (< txId >_o< num >), inputTag/outputTag
- blockShed, blockChain, blockSpawner, blocksEntropy
- txSpawner, txUStamp, txComission, txScript (nativeScript), txKriTotal
- blockPScore (block prediction score), blockComission, blockUStamp
- merkleRoot
- orfaned blockSheds
- Unspent Transaction Output (UTXO)
- utx (uncofirmed tx)
- timeHash, thNext, thNowTop
- mining, miners, heavyMiner, microMiner, evilMiner
- miningLoot, mineProposal
- clientSpvMode
- clientTrustedPeers

***
Constants

- miningLoot: 100 kri
- timeHashResolution: 300 сек (5 минут)
- clientWhitelistedSites: Wikipedia, Facebook, Twitter, G+, Tumblr, эти сайты хорошо/предсказуемо умеют работать с безопасностью и другими факторами
- limitMineProposalValidity: 30 дней
- limitMineProposalMinBalance: <число майнеров, получивших miningLoot за 300 дней>/300*miningLoot*0,30
- limitTxMinComission: 1 kc (0.01 kri) + 1kc за каждый байт свыше 500 + 1kc за каждый полный limitTxGcMinInterval по UTXO
- limitMaxScriptSize: 1000b
- limitMaxTxSize: 1000b
- limitTxPerBlock: 100
- limitTxGcMinInterval: 30 дней