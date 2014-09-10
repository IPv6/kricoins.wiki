blockChain resolution
- майнерами рассылаются blockProposals по запросу (клиент сообщает от какого корня, по нарастающей если нет пересечений), ищется общий предок
- берутся ветки от общего предка (commonRoot) и до текущего timeHash
- по каждому блоку считается blockPScore
- клиент при наличии нескольких blockProposals-ов все клиенты из имеющихся выбирают оптимальный (единственным сходимым образом по алгоритму blockPScoreCompare)

***
mining
- miningLoot и blockComission может уходить на разные адреса. miningLoot равномерно распределен между майнерами, blockComission всегда уходит сгенерившему блок
- выдается одному из добавивших mineProposal за последний период либо blockSpawner-у

***
blockPScore/blockPScoreCompare
- составной иерархический. первая часть - timeHash+wId майнера. вторая часть - timeHash+kriTotal+blocksEntropy в транзакциях
- blocksEntropy - сумма (объемы)+разнообразие+антициклы. при наличии нескольких блоков - blockPScore складываются и дополнительно меняются на степень разнообразия wId в блоках
- при сравнении блоков (на один timeHash) лучший тот, у кого blockPScore ***
- blocksEntropy - кроме kriTotal также и к timeHash и хэшу предыдущего блока