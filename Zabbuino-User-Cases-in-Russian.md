##Предисловие

На этой периодически пополняющейся Wiki-странице описаны некоторые жизненные сценарии, в которых Zabbuino может оказаться полезной:

- Мониторинг небольшого помещения с применением информационного табло;
- Событийный оповещатель.

**Внимание**. Схемы сборок, приведенные в сценариях использования не являются законченным и абсолютно безошибочными. Однако, они могут быть легко проверены и откорректированы перед включением собранного устройства, так как в них применены типовые компоненты.



##Мониторинг небольшого помещения с применением информационного табло
###Необходимое оборудование
|          Деталь                       |     Модель/номинал    |   Количество  | Точка подключения к микроконтроллеру |
|---------------------------------------|-----------------------|-------------- |--------------------|
| MCU                                   | Arduino Nano (Optiboot loader)         |       1pcs    |  MISO, MOSI, SCK, SS pins |
| Network module                        | ENC28J60              |       1pcs    |                    |
| LCD                                   | 1602                  |       1pcs    |                    |
| I2C expander                          | PCF8574-based         |       1pcs    | I2C pins           |
| Combined humidity and pressure sensor | BME280                |       1pcs    | I2C pins          |
| Ambient light sensor                  | BH1750                |       1pcs    | I2C pins          |
| PIR sensor                            | HC-SR501              |       1pcs    | D2 pin    |
| Entry door switch                     | magnetic/reed switch or similar  |       1pcs    | D3 pin             |
| Local termometers                     | DS18B20 (1-Wire)      | произвольно   | D7 pin    |
| State LED                             | 3mm Red LED           |       1pcs    | D9 pin    |
| R1                                    | 4,7K ohm              |       1pcs    |                    |
| R2                                    | 1K ohm                |       1pcs    |                    |
| R3                                    | 10K ohm               |       1pcs    |                    |

###Соединение

![Zabbuino user case 01](https://cloud.githubusercontent.com/assets/12827470/16946929/beef09fe-4db4-11e6-9a37-2a793beef285.png)

###Примечания

Обратите внимание на то, что в данном случае рекомендовано использование для Arduino Nano загрузчика Optiboot. В противном случае прошивка может оказаться слишком большой для загрузки в микроконтроллер.

Механический магнитный датчик на входной двери может иметь дребезг контактов, поэтому следует принять меры по его подавлению.

Вывод информации на табло может быть произведен, например, с помощью периодически запускаемого через _cron_ сценария perl [sendTriggersReportToZabbuinosLCD.pl](https://raw.githubusercontent.com/zbx-sadman/Zabbuino/master/v1.0.0_pre-release/examples/sendTriggersReportToZabbuinosLCD.pl) (необходимо в исходном коде произвести изменение учетных данных для доступа к Zabbix API).

![Triggers report on Zabbuino's LCD](https://cloud.githubusercontent.com/assets/12827470/16979153/3b442d1e-4e68-11e6-8681-cce214790d00.jpg)


###Используемые команды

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

     zabbix_get -s 192.168.0.1 -k "PCF8574.LCDPrint[18,19,0x27,1,1602,0x01 48 65 6c 6c 6f]"


##Событийный оповещатель
###Необходимое оборудование
|          Деталь                       |     Модель/номинал    |   Количество  | Точка подключения к микроконтроллеру |
|---------------------------------------|-----------------------|-------------- |--------------------|
| MCU                                   | Arduino Nano (Optiboot loader)         |       1pcs    |  MISO, MOSI, SCK, SS pins |
| Network module                        | ENC28J60              |       1pcs    |                    |
| I2C expander                          | PCF8574-based         |       1pcs    | I2C pins           |
| Relay module                          | KY-019 relay module   |       1pcs    | D5 pin             |
| Buzzer                                | Just piezo speaker    |       1pcs    | D5 pin             |
| State LED                             | 3mm Red LED           |       1pcs    | D9 pin             |
| Event LEDs                            | 3mm Multicolored LED  |       7pcs    |                    |
| R1-R7                                 | at least 330 ohm      |       7pcs    |                    |
| R8                                    | 1K ohm                |       1pcs    |                    |

###Соединение

![Zabbuino user case 02](https://cloud.githubusercontent.com/assets/12827470/17017028/5512ab3a-4f3a-11e6-89db-cb830c065e0a.png)

###Примечания

[написать демо-скрипт]

###Используемые команды

Включить светодиод "Zabbix server works", подключенный к выходу P6 расширителя I2C

     zabbix_get -s 192.168.0.1 -k "I2C.BitWrite[18,19,0x20,,6,1]"

Активировать релейный модуль, подключенный к выходу P7 расширителя I2C

     zabbix_get -s 192.168.0.1 -k "I2C.BitWrite[18,19,0x20,,7,1]"

Включить только светодиоды "Information", "Average", "High" подключенные к выходам P1, P3, P4 (B00011010 => 26 или 0x1A) расширителя I2C

     zabbix_get -s 192.168.0.1 -k "I2C.Write[18,19,0x20,,26]"

Подать на 6 секунд сигнал частотой 11кГц на пьезодинамик 

     zabbix_get -s 192.168.0.1 -k "tone[5,11000,6]"

