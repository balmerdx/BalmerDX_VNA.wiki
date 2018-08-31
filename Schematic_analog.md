# Схема аналоговая и генератор.

[В деталях схему рекомендую смотреть в pdf варианте.](https://github.com/balmerdx/BalmerDX_VNA/blob/master/doc/wiki_img/schematic/analog_and_ad9958.pdf)

Она состоит из трех частей.

### Генератор
Генератор собран на AD9958. Тут важно, чтобы не было jitter. И чтобы подавлялась четная гармоника. Для уменьшения jitter-а используются низкошумящие линейные преобразователи TPS79318 и дроссели питания, которые обозначены как 100Z. Тут важно понимать, что это все более-менее борется с шумами питания на частотах выше 1 МГц. О шумах питания в более низкочастотном диапазоне должен беспокоиться блок питания. Т.е. обычный импульсный блок питания без фильтрации сильно ухудшит работу этого блока.

Для подавления второй гармоники используется дифференциальный вход EL5166.

![Генератор](https://raw.githubusercontent.com/balmerdx/BalmerDX_VNA/master/doc/wiki_img/schematic/sch1_ad9958.png)

### Аналоговая часть
Достаточно стандартная аналоговая часть для этого частотного диапазона. Более-менее линейные смесители SA612A которые не ослабляют сигнал. Даже наоборот, немножко усиливают. 3 канала. RX канал с резистивным мостом, чтобы подавать сигнал на измеряемый образец и ловить отраженный сигнал (см смеситель U2). TX канал на смесителе U1. И аж 3 штуки ADG736 переключателя, чтобы обеспечить проникновение каналов RX/TX на уровне не хуже 95 dB.

![Аналоговая часть](https://raw.githubusercontent.com/balmerdx/BalmerDX_VNA/master/doc/wiki_img/schematic/sch1_analog.png)

### Питание
Питание +5V, -5V для аналоговой части. +3V3 для цифровой части. Модуль U15 SGD53-SZ покупной. Он работает на частоте порядка 1 МГц и имеет крайне низкие шумы.

![Питание](https://raw.githubusercontent.com/balmerdx/BalmerDX_VNA/master/doc/wiki_img/schematic/sch1_analog_power.png)

### Готовые платы этого модуля
(https://raw.githubusercontent.com/balmerdx/BalmerDX_VNA/master/doc/wiki_img/schematic/board_sch1_front.JPG)
(https://raw.githubusercontent.com/balmerdx/BalmerDX_VNA/master/doc/wiki_img/schematic/board_sch1_back.JPG)
