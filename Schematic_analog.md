# Схема аналоговая и генератор.

[В деталях схему рекомендую смотреть в pdf варианте.](https://github.com/balmerdx/BalmerDX_VNA/blob/master/doc/wiki_img/schematic/analog_and_ad9958.pdf)

Она состоит из трех частей.

### Генератор
Генератор собран на AD9958. Тут важно, чтобы не было jitter. И чтобы подавлялась четная гармоника. Для уменьшения jitter-а используются низкошумящие линейные преобразователи TPS79318 и дроссели питания, которые обозначены как 100Z. Тут важно понимать, что это все более-менее борется с шумами питания на частотах выше 1 МГц. О шумах питания в более низкочастотном диапазоне должен беспокоиться блок питания. Т.е. обычный импульсный блок питания без фильтрации сильно ухудшит работу этого блока.

Для подавления второй гармоники используется дифференциальный вход EL5166.

![Генератор](https://raw.githubusercontent.com/balmerdx/BalmerDX_VNA/master/doc/wiki_img/schematic/sch1_ad9958.png)

### Аналоговая часть
![Аналоговая часть](https://raw.githubusercontent.com/balmerdx/BalmerDX_VNA/master/doc/wiki_img/schematic/sch1_analog.png)

### Питание
![Питание](https://raw.githubusercontent.com/balmerdx/BalmerDX_VNA/master/doc/wiki_img/schematic/sch1_analog_power.png)
