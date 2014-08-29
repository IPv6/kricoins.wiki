Welcome to the Kristallum wiki!
========

- First crypto-currency coin based on proof-of-prediction scheme with infinite stable emission, uniformly distributed over time and miners

- Uses unique "proof-of-prediction" scheme.

- CPU/GPU powers almost completely eliminated from "equation"

- Semi-automated mining, there is no need to run client/mining software all the time to gain loot. Miner have to fit some limitations though

- More security than bitcoin (bold claim :) )

- Short name of "Kristallum" is kricoins

***
плюсы: 
- награда распределяется равномерно - снижает риск "захвата" сети. любой может присоединиться в любой момент. у микро-майнеров всегда есть шанс, плюс за них считает вся система. Майнеры "защищены" от подкруток вперед всех
- привязка ко времени позволяет дать гарантию равномерности эмиссии, гарантию что нельзя заранее посчитать "правильный" блок
- мощность майнера выводится за рамки схемы. есть примерная оценка стоимости "взлома" сети, в зависимости от ее мощности, операции ниже этой оценки безопасны (выше тоже безопасны, потому что кроме экономики включаеются и вопросы сложности)

***
минусы:
- зависимость от внешнего генератора (википедии). зависимость очень условная и википедия на этом будет зарабатывать
- деанонимизация клиентов перед википедией/whitelist сайтами. очень условная, так как связать клиент и адрес трудно

***
- Written in Java, supports javascript scripting (for redeem scripts), json in all interops

***
- в json все числа - хексами
- внешние услуги: фактчекинг? amazon turkey?
- локтаймы транзакции: желательное время включения в блок (мин и макс)
- данные с транзакцией всегда идут с оплатой за "лишний" размер (комиссия за параметры размером выше нормы)
- json-формат транзакций, в массиве по индексу, хешируется текстовое представление. обязательно есть версия
- к аутпутам транзакции можно привязать dataBlob
- brain wallet, как в NXT: login..password. пока в блокчейне нет транзакций - пароль не установлен, после первой транзакции вход под левым паролем запрещен
- используется BigNumber для флоатов, без привязки к "железной" математике
