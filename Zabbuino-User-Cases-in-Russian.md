## Предисловие

На этой периодически пополняющейся Wiki-странице описаны некоторые жизненные сценарии, в которых Zabbuino может оказаться полезной:

- Мониторинг небольшого помещения с применением информационного табло;
- Событийный оповещатель №1;
- Событийный оповещатель №2;
- Мониторинг сада на подоконнике;
- "Сетевая карта" для APC SmartUPS;
- "Магический шар" сетевого администратора;
- "Метеостанция"-информер.

**Внимание**. Схемы сборок, приведенные в сценариях использования не являются законченным и абсолютно безошибочными. Однако, они могут быть легко проверены и откорректированы перед включением собранного устройства, так как в них применены типовые компоненты.



## Мониторинг небольшого помещения с применением информационного табло
### Необходимое оборудование
|          Деталь                       |     Модель/номинал    |   Количество  | Точка подключения к микроконтроллеру |
|---------------------------------------|-----------------------|-------------- |--------------------|
| MCU                                   | Arduino Nano 3.0 (Optiboot loader) | 1pcs |                    |
| Network module                        | ENC28J60 / W5100      |       1pcs    | MISO, MOSI, SCK, SS pins |
| LCD                                   | 1602                  |       1pcs    |                    |
| I2C expander                          | PCF8574-based         |       1pcs    | I2C pins           |
| Combined humidity and pressure sensor | BME280                |       1pcs    | I2C pins           |
| Ambient light sensor                  | BH1750                |       1pcs    | I2C pins           |
| PIR sensor                            | HC-SR501              |       1pcs    | D2 pin             |
| Entry door switch                     | magnetic/reed switch or similar | 1pcs| D3 pin             |
| Local termometers                     | DS18B20 (1-Wire)      | произвольно   | D7 pin             |
| State LED                             | 3mm Red LED           |       1pcs    | D9 pin             |
| R1                                    | 4,7K ohm              |       1pcs    |                    |
| R2                                    | 1K ohm                |       1pcs    |                    |
| R3                                    | 10K ohm               |       1pcs    |                    |

### Соединение

![Zabbuino user case 01](https://cloud.githubusercontent.com/assets/12827470/16946929/beef09fe-4db4-11e6-9a37-2a793beef285.png)
[Увеличить](https://cloud.githubusercontent.com/assets/12827470/16946929/beef09fe-4db4-11e6-9a37-2a793beef285.png)
### Примечания

Обратите внимание на то, что в данном случае рекомендовано использование для Arduino Nano загрузчика Optiboot. В противном случае прошивка может оказаться слишком большой для загрузки в микроконтроллер.

Механический магнитный датчик на входной двери может иметь дребезг контактов, поэтому следует принять меры по его подавлению.

**Внимание**, существуют модули с датчиком BH1750 без обязательных для шины I2C подтягивающих резисторов и понижающего стабилизатора напряжения. Применение таких модулей требует изменения схемы подключения.

Вывод информации на табло может быть произведен, например, с помощью периодически запускаемого через _cron_ сценария perl [sendTriggersReportToZabbuinosLCD.pl](https://raw.githubusercontent.com/zbx-sadman/Zabbuino/master/examples/sendTriggersReportToZabbuinosLCD.pl) (в исходном коде необходимо произвести изменение учетных данных для доступа к Zabbix API).

![Triggers report on Zabbuino's LCD](https://cloud.githubusercontent.com/assets/12827470/16979153/3b442d1e-4e68-11e6-8681-cce214790d00.jpg)

### Используемые команды

Узнать адреса термометров 1-Wire, расположенных в некоторых точках наблюдения

     zabbix_get -s 192.168.0.1 -k "OW.scan[7]"

Получить температуру в определенной точке

     zabbix_get -s 192.168.0.1 -k "DS18x20.Temperature[7,9,0x284bd6d4010000f5]"

Получить температуру окружающей среды

     zabbix_get -s 192.168.0.1 -k "BMP.Temperature[18,19,0x76]"

Получить величину атмосферного давления

     zabbix_get -s 192.168.0.1 -k "BMP.Pressure[18,19,0x76]"

Получить относительную влажность в помещении

     zabbix_get -s 192.168.0.1 -k "BME.Humidity[18,19,0x76]"

Получить величину освещенности помещения

     zabbix_get -s 192.168.0.1 -k "BH1750.light[18,19,0x23,0x10]"

Получить количество срабатываний PIR-сенсора

     zabbix_get -s 192.168.0.1 -k "extInt.count[2,0,3]"

Получить количество срабатываний магнитного датчика на входной двери (срабатывание на разрыв контакта).

     zabbix_get -s 192.168.0.1 -k "extInt.count[3,1,2]"

Получить текущее состояние магнитного датчика на входной двери.

     zabbix_get -s 192.168.0.1 -k "digitalRead[3]"

Вывести на экран слово "Hello"

     zabbix_get -s 192.168.0.1 -k "PCF8574.LCDPrint[18,19,0x27,1,1602,\x01Hello]"

## Событийный оповещатель №1
### Необходимое оборудование
|          Деталь                       |     Модель/номинал    |   Количество  | Точка подключения к микроконтроллеру |
|---------------------------------------|-----------------------|-------------- |--------------------|
| MCU                                   | Arduino Nano 3.0      |       1pcs    |                    |
| Network module                        | ENC28J60 / W5100      |       1pcs    | MISO, MOSI, SCK, SS pins |
| I2C expander                          | PCF8574-based         |       1pcs    | I2C pins           |
| Relay module                          | KY-019 relay module   |       1pcs    | D5 pin             |
| Buzzer                                | Just piezo speaker    |       1pcs    | D5 pin             |
| State LED                             | 3mm Red LED           |       1pcs    | D9 pin             |
| Event LEDs                            | 3mm Multicolored LED  |       7pcs    |                    |
| R1-R7                                 | at least 330 ohm      |       7pcs    |                    |
| R8                                    | 1K ohm                |       1pcs    |                    |

### Соединение

![Zabbuino user case 02](https://cloud.githubusercontent.com/assets/12827470/17017028/5512ab3a-4f3a-11e6-89db-cb830c065e0a.png)
[Увеличить](https://cloud.githubusercontent.com/assets/12827470/17017028/5512ab3a-4f3a-11e6-89db-cb830c065e0a.png)
### Примечания

[написать демо-скрипт]

### Используемые команды

Включить светодиод "Zabbix server works", подключенный к выходу P6 расширителя I2C

     zabbix_get -s 192.168.0.1 -k "I2C.BitWrite[18,19,0x20,,6,1]"

Активировать релейный модуль, подключенный к выходу P7 расширителя I2C

     zabbix_get -s 192.168.0.1 -k "I2C.BitWrite[18,19,0x20,,7,1]"

Включить только светодиоды "Information", "Average", "High" подключенные к выходам P1, P3, P4 (B00011010 => 26 или 0x1A) расширителя I2C

     zabbix_get -s 192.168.0.1 -k "I2C.Write[18,19,0x20,,26]"

Подать на 0,6 секунды сигнал частотой 11кГц на пьезодинамик 

     zabbix_get -s 192.168.0.1 -k "tone[5,11000,600]"

## Событийный оповещатель №2
### Необходимое оборудование
|          Деталь                       |     Модель/номинал     |   Количество  | Точка подключения к микроконтроллеру |
|---------------------------------------|------------------------|-------------- |--------------------|
| MCU                                   | Arduino Mini Pro (Atmega328) | 1pcs    |                    |
| Network module                        | ENC28J60 / W5100      |       1pcs    | MISO, MOSI, SCK, SS pins |
| Buzzer                                | Just piezo speaker     |       1pcs    | D3 pin             |
| Local termometers                     | DS18B20 (1-Wire)       |       2pcs    | D4 pin             |
| State LED                             | Square green LED       |       1pcs    | D9 pin             |
| LED Matrix module                     | MAX7219 8x8 Led module |       1pcs    | D7, D5, D6 pins    |
| R1 (DS18B20's pull-up resistor)       | 5,1K ohm               |       7pcs    |                    |
| R2 (State LED's resistor)             | 1K ohm                 |       1pcs    |                    |

### Соединение

### Прототип изделия
Информационный блок в интерфейсе Zabbix
![Zabbuino user case 02 version 2](https://cloud.githubusercontent.com/assets/12827470/17803967/264108ea-6602-11e6-91e4-9bace96f704c.png)

Отображение количества активных триггеров в виде столбчатой диаграммы
![Zabbuino user case 02 version 2](https://cloud.githubusercontent.com/assets/12827470/17803971/28bc4f62-6602-11e6-8882-055ff573d3ac.jpg)

"Начинка" прототипа cобытийного оповещателя №2
![Zabbuino user case 02 version 2](https://cloud.githubusercontent.com/assets/12827470/17803975/2acb9484-6602-11e6-8f9c-575a255bf529.jpg)

### Примечания
Вывод информации светодиодную матрицу может быть произведен, например, с помощью периодически запускаемого через _cron_ сценария perl [sendActiveTriggersBarChartToZabbuino.pl](https://raw.githubusercontent.com/zbx-sadman/Zabbuino/master/examples/sendActiveTriggersBarChartToZabbuino.pl) (в исходном коде необходимо произвести изменение учетных данных для доступа к Zabbix API).

### Используемые команды

Отобразить на светодиодной матрице лицо робота:

     zabbix_get -s 192.168.0.1 -k "MAX7219.write[7,5,6,1,0x2043435858434320]"

Получить с цифрового термометра DS18B20 температуру в районе чипа ENC28J60

     zabbix_get -s 192.168.0.1 -k "DS18x20.Temperature[4,9,0x284bd6d4010000f5]"

Издать встроенным пьезодинамиком сигнал частотой 1кГц на протяжении 100мс

     zabbix_get -s 192.168.0.1 -k "tone[5,1000,100]"

## Мониторинг сада на подоконнике
### Необходимое оборудование
|          Деталь                       |     Модель/номинал    |   Количество  | Точка подключения к микроконтроллеру |
|---------------------------------------|-----------------------|-------------- |--------------------|
| MCU                                   | Arduino Nano 3.0      |       1pcs    |                    |
| Network module                        | ENC28J60 / W5100      |       1pcs    | MISO, MOSI, SCK, SS pins |
| Ambient light sensor                  | BH1750                |       1pcs    | I2C pins           |
| Soil moisture sensor                  | Set of YL-69 & YL-38  |       3pcs    | A0, A1, A2, D5, D6, D7 |
| State LED                             | 3mm Red LED           |       1pcs    | D9 pin             |
| R1                                    | 1K ohm                |       1pcs    |                    |

### Соединение
![Zabbuino user case 03](https://cloud.githubusercontent.com/assets/12827470/17018350/052cb5b0-4f40-11e6-820f-601d3c3a2920.png)
[Увеличить](https://cloud.githubusercontent.com/assets/12827470/17018350/052cb5b0-4f40-11e6-820f-601d3c3a2920.png)

### Примечания
Погружаемые контактные щупы массово продаваемые на площадках Aliexpress, Dealextreme, Taobao и т.п. не имеют защитного покрытия и быстро выходят из строя. Для долговременных проектов стоит обратить внимание на щупы с покрытием из иммерсионного золота, например - [SparkFun Soil Moisture Sensor](https://www.sparkfun.com/products/13322).

При подключении цифровых выходов датчиков к цифровым входам микроконтроллера обнаружение минимально приемлемого уровня влажности почвы становится проще, но использование аналоговой части позволит следить за динамикой потребления/испарения влаги.

**Внимание**, существуют модули с датчиком BH1750 без обязательных для шины I2C подтягивающих резисторов и понижающего стабилизатора напряжения. Применение таких модулей требует изменения схемы подключения.

### Используемые команды

Получить значение влажности почвы, фиксируемый сенсором, подключенным к пину A0

     zabbix_get -s 192.168.0.1 -k "analogRead[14]"

Узнать, достигнут ли минимально приемлемый уровень влажности почвы, зафиксированный сенсором, подключенным к пину D5

     zabbix_get -s 192.168.0.1 -k "digitalRead[5]"

Получить величину освещенности помещения

     zabbix_get -s 192.168.0.1 -k "BH1750.light[18,19,0x23,0x10]"

## "Сетевая карта" для APC SmartUPS
### Необходимое оборудование
|          Деталь                       |     Модель/номинал    |   Количество  | Точка подключения к микроконтроллеру |
|---------------------------------------|-----------------------|-------------- |--------------------|
| MCU                                   | Arduino Nano 3.0      |       1pcs    |                    |
| Network module                        | ENC28J60 / W5100      |       1pcs    | MISO, MOSI, SCK, SS pins |
| RS-232 to UART convertor module       | MAX232 IC based       |       1pcs    | A2 (16), A3 (17) pins        |
| State LED                             | 3mm Red LED           |       1pcs    | D9 pin             |
| R1 (State LED's resistor)             | 1K ohm                |       1pcs    |                    |

### Соединение

![Zabbuino user case 04](https://cloud.githubusercontent.com/assets/12827470/21483526/987eda8e-cb94-11e6-8d99-dd219a75ae82.png)
[Увеличить](https://cloud.githubusercontent.com/assets/12827470/21483526/987eda8e-cb94-11e6-8d99-dd219a75ae82.png)

### Прототип изделия
![APC SmartUPS cheap network interface prototype](https://cloud.githubusercontent.com/assets/12827470/22284004/34d9f0da-e2f6-11e6-9583-fb91dff0c4e5.png)

### Примечания
Подключение выводов RX и TX выхода UART преобразователя интерфейса RS-232 допустимо к любым свободным пинам микроконтроллера.

Блок бесперебойного питания APC SmartUPS должен подключаться к преобразователю интерфейса RS-232 через фирменный кабель или его аналог по причине нестандартной разводки. Иные кабели работать не будут.

Описание команд доступно на странице [networkupstools - APC’s smart protocol] http://networkupstools.org/protocols/apcsmart.html).

### Используемые команды

Получить уровень заряда батареи  (команда "f")

     zabbix_get -s 192.168.0.1 -k "ups.apcsmart[16,17,0x66]"

Получить напряжение сети на входе UPS (команда "L")

     zabbix_get -s 192.168.0.1 -k "ups.apcsmart[16,17,0x4C]"

Немедленно выключить блок бесперебойного питания (команда "Z")

     zabbix_get -s 192.168.0.1 -k "ups.apcsmart[16,17,0x5A]"

## "Магический шар" сетевого администратора

Этот артефакт позволит вам быть в курсе состояния активных триггеров в Zabbix.

### Необходимое оборудование
|          Деталь                       |     Модель/номинал    |   Количество  | Точка подключения к микроконтроллеру |
|---------------------------------------|-----------------------|-------------- |--------------------|
| MCU                                   | Arduino Mini Pro (328)|       1pcs    |                    |
| Network module                        | ENC28J60 / W5100      |       1pcs    | MISO, MOSI, SCK, SS pins |
| RGB LED ring                          | WS2812/2811 LED ring  |       1pcs    | A3 (17) pin        |
| State LED                             | 3mm Red LED           |       1pcs    | D9 pin             |
| R1 (State LED's resistor)             | 1K ohm                |       1pcs    |                    |
| R2 (data pin protection resistor)     | 220 ohm               |       1pcs    |                    |

### Соединение
![Zabbuino user case 05](https://user-images.githubusercontent.com/12827470/28533329-5856992c-70a5-11e7-8860-4af6058f29eb.png)
[Увеличить](https://user-images.githubusercontent.com/12827470/28533329-5856992c-70a5-11e7-8860-4af6058f29eb.png)
### Прототип изделия
![Admin's Magic Ball top](https://user-images.githubusercontent.com/12827470/28516846-3f2efe2e-706b-11e7-92fa-dec539b2b646.jpg)
![Admin's Magic Ball bottom](https://user-images.githubusercontent.com/12827470/28516852-41d2fa0e-706b-11e7-8eb0-d706924edfec.jpg)

Режим "пропорциональное отображение цветов активных триггеров"
![Admin's Magic Ball proportional indication](https://user-images.githubusercontent.com/12827470/28516857-44462306-706b-11e7-81dc-aa853fdf8411.jpg)

Режим "отображение цвета активного триггера с наибольшей важностью"
![Admin's Magic Ball max severity indication](https://user-images.githubusercontent.com/12827470/28533453-d1900a94-70a5-11e7-8ad1-52e578d41f0f.jpg)

### Примечания
Прошивка микроконтроллера производится через порт UART при помощи, например, [USB to UART converter](https://www.google.ru/search?q=usb+uart+converter)

Стабилизатор на базе XL6009 не является обязательной частью схемы. 

Режим работы светодиодной сборки может быть установлен, например, с помощью периодически запускаемого через _cron_ сценария на языке Perl [colorizeMagicBall.pl](https://raw.githubusercontent.com/zbx-sadman/Zabbuino/master/examples/colorizeMagicBall.pl) (в исходном коде необходимо произвести изменение учетных данных для доступа к Zabbix API).

Подключение светодиодной сборки на базе WS2812/WS2811 допустимо к любому свободному пину микроконтроллера, переключаемому в цифровой режим.

### Используемые команды

Переключить светодиоды в режим отображения разных цветов

     zabbix_get -s 192.168.0.1 -k "ws2812.sendraw[17,0x00FF00 001100 0000FF 000011 FF0000 110000 003333 330033]"

## "Метеостанция"-информер

Полезный настольный прибор, отображающий посылаемые с сервера Zabbix сообщения и текущие параметры окружающей среды: 
- Два набора температура/влажность - датчики могут расположены внутри и вовне помещения;
- Давление;
- Концентрацию Co2.

Так же, цветом RGB-светодиода индицируется качество воздуха - хорошее, удовлетворительное и плохое. 

### Необходимое оборудование
|          Деталь                       |     Модель/номинал    |   Количество  | Точка подключения к микроконтроллеру |
|---------------------------------------|-----------------------|-------------- |--------------------|
| MCU                                   | Arduino Mini Pro (328)|       1pcs    |                    |
| Network module                        | W5100                 |       1pcs    | MISO, MOSI, SCK, SS pins |
| LCD                                   | 2004                  |       1pcs    |                    |
| I2C expander for LCD                  | PCF8574-based         |       1pcs    | D4, D5 (SoftTWI bus) |
| Pressure sensor                       | BMP280                |       1pcs    | D4, D5 (SoftTWI bus) |
| Info LED                              | WS2812/2811 LED module|       1pcs    | A3 (17) pin        |
| State LED                             | 3mm Red LED           |       1pcs    | D9 pin             |
| Co2 sensor                            | MH-Z14 / MH-Z19       |       1pcs    | D2 (PWM connection used) |
| R1, R2, R3, R5                        | 300 - 470 Ohm         |       4pcs    |                    |
| R4, R6                                | 4.7 - 5.1 kOhm        |       2pcs    |                    |
| IC2                                   | AMS1117               |       1pcs    |                    |
| С1                                    | 100uF x 25V           |       1pcs    |                    |
| C2                                    | 47uF x 16V            |       1pcs    |                    |

### Соединение

![Zabbuino user case 06](https://user-images.githubusercontent.com/12827470/31720755-21e8a9a2-b420-11e7-95c0-1f5f6c6c739b.png)

[Увеличить](https://user-images.githubusercontent.com/12827470/31720755-21e8a9a2-b420-11e7-95c0-1f5f6c6c739b.png)

### Прототип изделия
![Zabbix environment monitoring station & informer front](https://user-images.githubusercontent.com/12827470/32143842-168ebeda-bcc1-11e7-93cd-ab2f3f5a02d4.jpg)
![Zabbix environment monitoring station & informer inside 01](https://user-images.githubusercontent.com/12827470/32143838-11610a58-bcc1-11e7-9c56-e83d39c44f35.jpg)
![Zabbix environment monitoring station & informer inside 02](https://user-images.githubusercontent.com/12827470/32143846-1b5915e6-bcc1-11e7-9352-d85c907f5941.jpg)

[Стартовый экран №1](https://user-images.githubusercontent.com/12827470/32143884-a7b18bd6-bcc1-11e7-90d9-32d4687808e2.jpg)

[Стартовый экран №2](https://user-images.githubusercontent.com/12827470/32143885-a8ef2292-bcc1-11e7-8902-703e804feea6.jpg)

### Примечания
Данное устройство работает на [экспериментальной редакции Zabbuino 1.2.2](https://github.com/zbx-sadman/zabbuino/tree/experimental)

Плагин, обеспечивающий вывод на LCD дисплей показаний датчиков и работу светодиода, отражающего текущий уровень Co2 расположен тут: [Библиотека плагинов](https://github.com/zbx-sadman/zabbuino/tree/master/plugins)

Прошивка микроконтроллера производится через порт UART при помощи, например, [USB to UART converter](https://www.google.ru/search?q=usb+uart+converter). Для получения полной заявленной функциональности рекомендовано использование для платы Arduino загрузчика Optiboot. В противном случае процесс загрузки может прерваться с ошибкой по причине избыточного размера прошивки.

Стабилизатор на базе XL6009 не является обязательной частью схемы. 

Будьте осмотрительны при выборе/замене C2, LDO xx1117 критичны к ESR выходного конденсатора, рекомендуемое значение - 0.3 ... 22 Ω. Выход за пределы этого диапазона чреват нестабильной работой стабилизатора, сопровождающейся _быстрым и сильным нагревом_.

Выводы, используемые для подключения сенсоров и индикаторов, их адреса и параметры запросов к ним, а так же уровни качества воздуха могут быть переназначены при конфигурировании скетча и редактировании файла _plugins.ino_ [на данный момент проходит проверку, оптимизацию и документирование].

Сообщения с сервера Zabbix могут быть отосланы с помощью механизма "Действий" (Action), внешних скриптов и команды _PCF8574.LCDPrint[...]_.
