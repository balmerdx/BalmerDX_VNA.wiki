# ADC и цифровая часть

[В деталях схему рекомендую смотреть в pdf варианте.](https://github.com/balmerdx/BalmerDX_VNA/blob/master/doc/wiki_img/schematic/digital_and_adc.pdf)

На схеме есть две основные микросхемы CS4272 используется как 24-х битный ADC. STM32F405 - микропроцессор.  Микросхема Flash M25P16 не используется, и запаивать ее не требуется.

### Разводка ножек микропроцессора
Тут комментировать нечего. Главное, прошивка внутри микропроцессора. А ножки разводятся достаточно тривиально.
![Микропроцессор](https://raw.githubusercontent.com/balmerdx/BalmerDX_VNA/master/doc/wiki_img/schematic/sch2_STM32F405.png)

### Периферия
Из периферии у нас:
* CS4272 который используется как ADC (разъем P7 аналоговый вход и выбор RX/TX канала)
* Дисплей ILI9481 с параллельным интерфейсом (разъем P3)
* Генератор AD9958, который находится в аналоговой части (разъем P5)
* Два энкодера (разъем P4)
* USB<->UART CP2102 (разъем P1)
* SPI Flash M25P16 (не используется в этом проекте)


![Периферия](https://raw.githubusercontent.com/balmerdx/BalmerDX_VNA/master/doc/wiki_img/schematic/sch2_cs4272.png)

### Внешний вид
Внешний вид цифровой части. В правом верхнем углу - затычка входа питания и CP2102 преобразователя.

![Платы](https://raw.githubusercontent.com/balmerdx/BalmerDX_VNA/master/doc/wiki_img/schematic/board_sch2_and_sch3.JPG)
