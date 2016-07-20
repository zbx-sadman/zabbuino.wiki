##Мониторинг небольшого помещения с применением информационного табло

|          Деталь                       |     Модель/номинал    |   Количество  | Точка подключения  |
|---------------------------------------|-----------------------|-------------- |--------------------|
| MCU                                   | Arduino Nano (Optiboot loader)         |       1 шт    |                    |
| Network module                        | ENC28J60              |       1 шт    |                    |
| LCD                                   | 1602                  |       1 шт    |                    |
| I2C expander                          | PCF8574-based         |       1 шт    | пины I2C           |
| Combined humidity and pressure sensor | BME280                |       1 шт    | пины I2C           |
| Ambient light sensor                  | BH1750                |       1 шт    | пины I2C           |
| PIR sensor                            | HC-SR501              |       1 шт    | цифровой пин D2    |
| Entry door switch                     | magnetic/reed switch or similar  |       1 шт    | цифровой пин D3             |
| Local termometers                     | DS18B20 (1-Wire)      | произвольно   | цифровой пин D7    |
| State LED                             | 3mm Red LED           |       1 шт    | цифровой пин D9    |
| R1                                    | 4,7кОм                |       1 шт    |                    |
| R2                                    | 1кОм                  |       1 шт    |                    |
| R3                                    | 10кОм                 |       1 шт    |                    |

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






