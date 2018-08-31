# ADC и цифровая часть

[В деталях схему рекомендую смотреть в pdf варианте.](https://github.com/balmerdx/BalmerDX_VNA/blob/master/doc/wiki_img/schematic/digital_and_adc.pdf)

На схеме есть две основные микросхемы CS4272 используется как 24-х битный ADC. STM32F405 - микропроцессор.  Микросхема Flash M25P16 не используется, и запаивать ее не требуется.

### Разводка ножек микропроцессора
![Микропроцессор](https://raw.githubusercontent.com/balmerdx/BalmerDX_VNA/master/doc/wiki_img/schematic/sch2_STM32F405.png)

### Периферия
И
![Периферия](https://raw.githubusercontent.com/balmerdx/BalmerDX_VNA/master/doc/wiki_img/schematic/sch2_cs4272.png)
