Ограничения изначально немного завышены, так как проще их снижать со временем, чем вводить на ходу при необходимости

***
Общие
- "разрешение" timeHash - timeHashResolution. два нуля на конце стампа это клево )
- минимальная комиссия: limitTxMinComission
- redeemWid скрипты проходят нормализацию, размером до limitMaxScriptSize
- miningLoot на 1 timeHash. blockComission отдельно, уходит blockSpawner
- ограничения для майнера: mineProposal в течении последних limitMineProposalValidity дней, баланс не ниже limitMineProposalMinBalance. чем больше майнеров - тем выше минимальный "залог" для майнинга

***
Транзакционные. Ограничения на размеры и количество
- максимальный размер обычной транзакции - limitMaxTxSize
- фиксированное количество транзакций в блоке - limitTxPerBlock
