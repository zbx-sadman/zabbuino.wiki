**Beware, Google translator used**

Dear users, i'm sorry, but this manual is obsolete at most. Now i haven't free time to make translation from Russian manual.

####Zabbix Agent
#####agent.ping
Options: none.
а
Returns: '1'

     zabbix_get -s 192.168.0.1 -k "agent.ping"
     1

#####agent.hostname
Options: none.

Returns: host name.

Note: the host name can be changed in the source code, and with _set.hostname_ command.

     zabbix_get -s 192.168.0.1 -k "agent.hostname"
     zabbuino.local.net

#####agent.version
Options: none.

Returns: agent version.

     zabbix_get -s 192.168.0.1 -k "agent.version"
     Zabbuino 1.0.0

####System metrics
#####sys.uptime
Options: none.

Returns: the elapsed time since the system [re]start.

     zabbix_get -s 192.168.0.1 -k "sys.uptime"
     4060

#####sys.cmd.count
Options: none.

Returns: the number of commands processed (not returned ZBX_NOTSUPPORTED) since the system [re]start.

     zabbix_get -s 192.168.0.1 -k "sys.cmd.count"
     551

#####sys.cmd.timemax[resetCounter]
Options: 
- _resetCounter_ - counter reset sign.

Action: counter will reset if option _resetCounter_ is exist.

Returns: the maximum time spent in command processing since system [re]start.

Note: Network connection processing and request parsing overheads not taken into account.

     zabbix_get -s 172.16.100.228 -k "delay[1032]"
     1
     zabbix_get -s 192.168.0.1 -k "sys.cmd.timemax"
     1034
     zabbix_get -s 192.168.0.1 -k "sys.cmd.timemax[a]"
     0

#####sys.ram.free
Options: none.

Returns: the amount of free MCU's RAM (memory size, located between the end of the heap and the beginning of the stack), obtained in periodic collection system metrics.

Units: байт.

     zabbix_get -s 192.168.0.1 -k "sys.ram.free"
     1067

#####sys.ram.freeMin
Options: none.

Returns: the minimum amount of free MCU's RAM, obtained in periodic collection system metrics.

Units: byte.

     zabbix_get -s 192.168.0.1 -k "sys.ram.freeMin"
     1050

#####sys.vcc
Options: none.

Returns: the current value of the voltage on the MCU's VCC input.

Units: mV.

Note: when you connect the power supply to the RAW(VIn) pin, the measured value will differ from that applied to the amount of voltage regulator drop.

     zabbix_get -s 192.168.0.1 -k "sys.vcc"
     4630

#####sys.vccMin
Options: none.

Returns: the minimum value of the voltage on the MCU's VCC input, obtained in periodic collection system metrics.

Units: mV.

Note: when you connect the power supply to the RAW(VIn) pin, the measured value will differ from that applied to the amount of voltage regulator drop.

     zabbix_get -s 192.168.0.1 -k "sys.vccMin"
     4611

#####sys.vccMax
Options: none.

Returns: the maximum value of the voltage on the MCU's VCC input, obtained in periodic collection system metrics.

Units: mV.

Note: when you connect the power supply to the RAW(VIn) pin, the measured value will differ from that applied to the amount of voltage regulator drop.

     zabbix_get -s 192.168.0.1 -k "sys.vccMax"
     4669


#####sys.mcu.name
Options: none.

Returns: MCU's name

Note: name is defined in the header file _avr_cpunames.h_

     zabbix_get -s 192.168.0.1 -k "sys.mcu.name"
     ATmega328P

#####sys.net.module
Options: none.

Returns: network module name.


Note: the name is setted depending on the connected library (Ethernet / UIPEthernet) and can be changed independently in the header file _zabbuino.h_

     zabbix_get -s 192.168.0.1 -k "sys.net.module"
     W5xxx

####System settings and state
#####set.hostname[password, hostname]
Options: 
- _password_ - password used to change the system properties;
- _hostname_ - new hostname.

Action: if _password_ is matched to system password and _hostname_ is not empty, new node name will installed and stored in the EEPROM.

Returns: on success - '1', on fail - '0'. 

Note: password checking caused only when _netConfig.useProtection_ set to '1' ( 'true'). Refer to _set.sysprotect_, command, and SYS_DEFAULT_PROTECTION macro in _zabbuino.h_. 

     zabbix_get -s 192.168.0.1 -k "agent.hostname"
     zabbuino.local.net
     zabbix_get -s 192.168.0.1 -k "set.hostname[1234,my.little.agent]"
     1
     zabbix_get -s 192.168.0.1 -k "agent.hostname"
     my.little.agent

#####set.password[oldPassword, newPassword]
Options: 
- _oldPassword_ - password used to change the system properties;
- _newPassword_ - new system password.

Action: if _oldPassword_ is matched to system password and _newPassword_ is not empty, new password will installed and stored in the EEPROM.

Returns: on success - '1', on fail - '0'. 

Note: password checking caused only when _netConfig.useProtection_ set to '1' ( 'true'). Refer to _set.sysprotect_, command, and SYS_DEFAULT_PROTECTION macro in _zabbuino.h_. 

     zabbix_get -s 192.168.0.1 -k "set.hostname[1234,my.little.agent]"
     1
     zabbix_get -s 192.168.0.1 -k "set.password[1234,4321]"
     1
     zabbix_get -s 192.168.0.1 -k "set.hostname[1234,zabbuino.local.net]"
     0

#####set.sysprotect[password, protection]
Options: 
- _password_ - password used to change the system properties;
- _protection_ - system protection sign. '1' - protection is on, otherwise - protection is off.

Action: if _password_ is matched to system password and _protection_ is not empty, _netConfig.useProtection_ system parameter will changed and stored in the EEPROM.

Returns: on success - '1', on fail - '0'. 

Note: password checking caused only when _netConfig.useProtection_ set to '1' ( 'true'). Refer to _set.sysprotect_, command, and SYS_DEFAULT_PROTECTION macro in _zabbuino.h_. 

     zabbix_get -s 192.168.0.1 -k "set.hostname[1234,my.little.agent]"
     1
     zabbix_get -s 192.168.0.1 -k "set.password[1234,4321]"
     1
     zabbix_get -s 192.168.0.1 -k "set.hostname[1234,zabbuino.local.net]"
     0
     zabbix_get -s 192.168.0.1 -k "set.sysprotect[4321,0]"
     1
     zabbix_get -s 192.168.0.1 -k "set.hostname[1234,zabbuino.local.net]"
     1
     zabbix_get -s 192.168.0.1 -k "agent.hostname"
     zabbuino.local.net


#####set.network[password, useDHCP, macAddress, ipAddress, ipNetmask, ipGateway]
Options: 
- _password_ - password used to change the system properties
- _useDHCP_ - sign that defined DHCP using on system start, 1 - enabled, 0 - disabled. Not taken into account when firmware compiled without DHCP support. Ignored when firmware compiled with _FEATURE\_NET\_DHCP\_FORCE_ option;
- _macAddress_ - network module MAC-address, must be specified in the hexadecimal: 0xAABBCCDDEEFF;
- _ipAddress_ - IP-address, must be specified in the hexadecimal: http://www.miniwebtool.com/ip-address-to-hex-converter/
- _ipNetmask_ - subnet mask, must be specified in the hexadecimal: -"-"-
- _ipGateway_ - gateway address, must be specified in the hexadecimal: -"-"-

Action: if _password_ is matched to system password and other data considered correct, network settings will changed and stored in the EEPROM.

Returns: on success - '1', on fail - '0'. 

Note: password checking caused only when _netConfig.useProtection_ set to '1' ( 'true'). Refer to _set.sysprotect_, command, and SYS_DEFAULT_PROTECTION macro in _zabbuino.h_. 

Note: need to restart by power off-on cycle or using _reboot_ command to applying ne network settings.

     zabbix_get -s 192.168.0.1 -k "set.network[1234,0,0xDEADBEEFFEED,0xC0A80001,0xFFFFFF00,0xC0A800FE]"
     1
     zabbix_get -s 192.168.0.1 -k "reboot[1234]"
     1

#####reboot[password]
Options: 
- password - password used to change the system properties;

Action: if _password_ is matched to system password, MCU will jump to address 0x00 (soft reset).

Returns: on success - '1', on fail - '0'. 

Note: password checking caused only when _netConfig.useProtection_ set to '1' ( 'true'). Refer to _set.sysprotect_, command, and SYS_DEFAULT_PROTECTION macro in _zabbuino.h_. 

     zabbix_get -s 192.168.0.1 -k "reboot[1234]"
     1

####Arduino Programm language
#####analogWrite[pin, value]
Options: 
- _pin_ - the pin to write to;
- _value_ - the duty cycle: between 0 (always off) and 255 (always on).

Action: PWM value on _pin_ will changed. 

Returns: on success - '1', on fail - '0'. 

Note: the command is the wrapper of [analogWrite()](www.arduino.cc/en/Reference/AnalogWrite). Non-PWM pins going to HIGH-state. Nothing happens If pin is protected (refer to _port\_protect_ array). 

**Warning** _analogWrite()_ change pin's mode to OUTPUT independly.

     zabbix_get -s 192.168.0.1 -k "analogWrite[6,127]"
     1
     **Led that connected to D6, will be fired up on half of brightness**

#####analogRead[pin, analogReferenceSource]
Options: 
- _pin_ - the number of the analog input pin to read from.
- _analogReferenceSource_ - source of the reference voltage that changed before reading data. Refer to _analogReference_ command.

Returns: value (0..1023) that returned by ADC, assigned to _pin_.

Note: the command is the extended wrapper of [analogRead()](www.arduino.cc/en/Reference/AnalogRead). This command applied to 'analog' pins only. Pin's INPUT and INPUT_PULLUP state must be set in _port\_mode_ and _port\_pullup_ arrays. Otherwise, the obtained data can be unexpected.

Note: the number of the pin must be 'as in system' - not 0 (for A0), but 14.

     zabbix_get -s 192.168.0.1 -k "analogRead[14]"
     314 

#####analogReference[source]
Options: 
- _source_ - source of the reference voltage used for analog input (0..N). Values of option can be found in header file _Arduino.h_.

Returns: on success - '1', on fail - '0'. 

Note: the command is the wrapper of [analogReference()](www.arduino.cc/en/Reference/AnalogReference).

     zabbix_get -s 192.168.0.1 -k "analogReference[0]"
     1
     **Say to use external source, connected to AREF**

     zabbix_get -s 192.168.0.1 -k "analogReference[2]"
     1
     **Say to ATmega2560 to use internal source 1.1V**

#####delay[time]
Options: 
- _time_ - the number of milliseconds to pause.

Returns: on success - '1', on fail - '0'. 

Action: runtime is delayed for the amount of _time_ msec.

Note: the command is the wrapper of [delay()](www.arduino.cc/en/Reference/Delay).

     time zabbix_get -s 192.168.0.1 -k delay[1001]
     1005


#####digitalWrite[pin, value]
Options: 
- _pin_ - the pin number;
- _value_ - value to be set on _pin_.

Returns: on success - '1', on fail - '0'. 

Action: pin state is changed. 

Note: the command is the wrapper of [digitalWrite()](www.arduino.cc/en/Reference/DigitalWrite). Nothing happens If pin is protected (refer to _port\_protect_ array).

     zabbix_get -s 192.168.0.1 -k digitalWrite[7,1]
     1
     **D7 will be set to HIGH state**

#####digitalRead[pin]
Options:
- _pin_ - the number of the digital pin you want to read.

Returns: value that "read" from _pin_ (HIGH/LOW).

Note: the command is the wrapper of [digitalRead()](www.arduino.cc/en/Reference/DigitalRead). Pin's INPUT mode and INPUT_PULLUP state must be set in _port\_mode_ and _port\_pullup_ arrays. Otherwise, the obtained data can be unexpected.

     zabbix_get -s 192.168.0.1 -k "digitalRead[4]"
     0

#####tone[pin, frequency, duration]
Options: 
- _pin_ - the pin on which to generate the tone;
- _frequency_ - the frequency of the tone in hertz; 
- _duration_ - the duration of the tone in milliseconds (optional).

Action: generation of "square wave" with _frequency_ for _duration_ (if given) begins on _pin_.

Returns: on success - '1', on fail - '0'. 

Note: the command is the wrapper of [tone()](www.arduino.cc/en/Reference/Tone). Pin's OUTPUT mode and LOW state must be set in _port\_mode_ and _port\_pullup_ arrays. Nothing happens If pin is protected (refer to _port\_protect_ array).

     zabbix_get -s 192.168.0.1 -k "tone[6,11000]"
     1
     **beeper on D6 got 11kHz "square wave"**

#####noTone[pin]
Options: 
- _pin_ - the pin on which to stop generating the tone.

Action: generation of "square wave" stops on _pin_

Returns: on success - '1', on fail - '0'. 

Note: the command is the wrapper of [noTone()](www.arduino.cc/en/Reference/NoTone). Pin's OUTPUT mode and LOW state must be set in _port\_mode_ and _port\_pullup_ arrays. Nothing happens If pin is protected (refer to _port\_protect_ array).

     zabbix_get -s 192.168.0.1 -k "noTone[6]"
     1
     **beeper on D6 will become silent**

#####randomSeed[value]
Options: 
- _value_ - pass a number to generate the seed.

Action: the pseudo-random number generator is initializes by _value_.

Returns: on success - '1', on fail - '0'. 

Note: the command is the wrapper of [randomSeed()](www.arduino.cc/en/Reference/randomSeed).

     zabbix_get -s 192.168.0.1 -k "randomSeed[91]"
     1
     **the pseudo-random number generator is initializes by 91**

#####random[min, max]
   Options: 
- _min_ - lower bound of the random value, inclusive (optional);
- _max_ - upper bound of the random value, exclusive.

Returns: next of pseudo-random number

Note: the command is the wrapper of [random()](www.arduino.cc/en/Reference/random).

     zabbix_get -s 192.168.0.1 -k "random[6,77]"
     38

#####shiftOut[dataPin, clockPin, latchPin, bitOrder, value]
Options: 
- _dataPin_ -  the pin on which to output each bit;
- _clockPin_ - the pin to toggle once the dataPin has been set to the correct value;
- _latchPin_ - the pin to latch shift register while data is written to its (optional);
- _bitOrder_ - which order to shift out the bits; either MSBFIRST or LSBFIRST (Most Significant Bit First, or, Least Significant Bit First);
- _value_ - the data to shift out.

Action: Shifts out a _value_ one bit at a time. Each bit is written in turn to a data pin, after which a clock pin is pulsed. If _latchPin_ defined - its go LOW on start data pushing and go HIGH on the end.

Returns: on success - '1', on fail - '0'. 

Note: the command is the extended wrapper of [shiftOut()](http://www.arduino.cc/en/Reference/ShiftOut). 
The _value_ options can be decimal, and hexadecimal (with _0x_ prefix). With _value_ defined as decimal, almost impossible to use the cascaded shift registers due Arduino's _shiftOut()_ requires one byte sized _value_. 
It gives control of not more than the 8 actuators devices or leds possible. For workaround of this case Zabbuino can operate hexadecimal values (strings). Size of that string is limited only by available RAM for arguments buffer (refer to _#define ARGS_MAX .._).
Pins OUTPUT mode and LOW state must be set in _port\_mode_ and _port\_pullup_ arrays. Nothing happens If pins is protected (refer to _port\_protect_ array).


     zabbix_get -s 192.168.0.1 -k "shiftOut[3,4,5,0,85]"
     1
     **to shift register connected by _dataPin_, _clockPin_, and _latchPin_ to D3, D4, and D5, pushed 85, LSBFIRST bit order is used**

     zabbix_get -s 192.168.0.1 -k "shiftOut[3,4,,1,0x6426]"
     1
     **to shift register that haven't latch and connected by _dataPin_, and _clockPin_ to D3, and D4 pushed 0x6426, MSBFIRST bit order is used**

####Environment sensors
#####OW.scan[pin]
Options: 
- _pin_ - the pin number to which 1-Wire devices was connected.

Returns: device's addresses list founded on 1-Wire bus, that connected to _pin_.

     zabbix_get -s 192.168.0.1 -k "OW.scan[2]"
     0x2888D8D401000091
     0x284AE0D4010000DA
     0x28D1A0D40100007A

#####I2C.scan[sdaPin, sclPin]
Options: 
- _sdaPin_ - the pin used for I2C's SDA;
- _sclPin_ - the pin used for I2C's SCL.

Returns: device's addresses list founded on I2C bus, that connected to _sdaPin_, and _sclPin_.

Note: values of _sdaPin_, _sclPin_ presently not used (_Wire_ library use default I2C pins) and reserved for future.

     zabbix_get -s 192.168.0.1 -k "I2C.Scan[18,19]"
     0x77
     0x23

#####DS18x20.temperature[pin, resolution, id]
Options: 
- _pin_ - the pin number to which 1-Wire devices was connected;
- _resolution_ - thermometer resolution - 9..12 bit;
- _id_ - ID (address) of thermometer. Must be specified in the hexadecimal (with _0x_ prefix).

Returns: temperature, obtained from digital thermometer DS18x20.

Units: Celsius degree.

Note: the accuracy of the thermometer (1/2 ... 1/16 C) depends on the _resolution_ option. From it also depends time of command execution.
The maximum time of measuring **by sensor** is 825ms (_resolution_ = 12bit). If _id_ option is not specified - data read from first thermometer found on the 1-Wire bus.
ID (address) of the DS18x20 device can be obtained using commands _OW.Scan_. Pins OUTPUT mode and LOW state must be set in _port\_mode_ and _port\_pullup_ arrays. Nothing happens If pins is protected (refer to _port\_protect_ array).
The '-127' value was returned when processing error occurs - bad electrical connection, CRC error, wrong ID scecified, or thermometer model not supported.

     zabbix_get -s 192.168.0.1 -k "DS18x20.Temperature[2,9,0x284bd6d4010000f5]"
     25.5000

#####DHT.temperature[pin, model]
Options: 
- _pin_ - the pin number to which DHT/AM sensor was connected;
- _model_ - the sensor model ID: 11 (DHT11), 21 (DHT21, AM2301), 22 (DHT22, AM2302).

Returns: temperature, obtained from digital sensor.

Units: Celsius degree.

Note: The '-127' value was returned when processing error occurs - bad electrical connection, CRC error. If sensor model ID is wrong or not specified, temperature calculation for DHT22 sensor is used.

**Warning** command set pin mode independly. But i recommend init the _pin_ as OUTPUT.

     zabbix_get -s 192.168.0.1 -k DHT.Temperature[4,22]
     26.5

#####DHT.humidity[pin, model]

Options: 
- _pin_ - the pin number to which DHT/AM sensor was connected;
- _model_ - the sensor model ID: 11 (DHT11), 21 (DHT21, AM2301), 22 (DHT22, AM2302).

Returns: relative humidity level, obtained from digital sensor.

Units: % (percent)

Note: The '-127' value was returned when processing error occurs - bad electrical connection, CRC error. If sensor model ID is wrong or not specified, relative humidity level calculation for DHT22 sensor is used.

**Warning** command set pin mode independly. But i recommend init the _pin_ as OUTPUT.

     zabbix_get -s 192.168.0.1 -k DHT.Humidity[4,22]
     43.1

#####BMP.temperature[sdaPin, sclPin]
Options: 
- _sdaPin_ - the pin used for I2C's SDA;
- _sclPin_ - the pin used for I2C's SCL.

Returns: temperature, obtained from digital sensor.

Units: Celsius degree.

Note: the accuracy of the thermometer is 0,1C. Values of _sdaPin_, _sclPin_ presently not used (_Wire_ library use default I2C pins) and reserved for future.

     zabbix_get -s 192.168.0.1 -k BMP.Temperature[18,19]
     24.6

####BMP.pressure[sdaPin, sclPin, overSampling]
Options: 
- _sdaPin_ - the pin used for I2C's SDA;
- _sclPin_ - the pin used for I2C's SCL.
- overSampling -  hardware pressure sampling accuracy modes: 0 - ultra low power, RMS noise = 6Pa, conversion time = 4,5ms ... 3 - ultra high resolution, RMS noise = 3Pa, conversion time = 25,5ms. Refer to BMP085/180 datasheet for more information.

Returns: pressure value, obtained from digital sensor.

Units: Pa (Pascal).

Note: Values of _sdaPin_, _sclPin_ presently not used (_Wire_ library use default I2C pins) and reserved for future.

     zabbix_get -s 192.168.0.1 -k "BMP.Pressure[18,19,3]"
     99478

####extInt.count[intPin, intNumber, mode]
Options: 
- _intPin_ - the pin number that linked to an external interrupt;
- _intNumber_ - interrupt number. Refer to [AttachInterrupt](www.arduino.cc/en/Reference/AttachInterrupt) for more information.
- _mode_ - defines when the interrupt should be triggered: 0 - LOW, 1 - CHANGE, 2 - FALLING, 3 - RISING

Returns: value of counter that was increased on any interruption event.

Note: value of _intNumber_ option presently not used (_intPin_ defines interrupt number) and reserved for future.

Note: Attach of interrupt occurs on first calling of the command. When command is called with a different from the previous value of the _mode_ option, interrupt is deattached and attached with new _mode_, counter is reset.

     zabbix_get -s 192.168.0.1 -k "extInt.count[2,0,3]"
     305

####incEnc.count[terminalAPin, terminalBPin, intNumber, initialValue] 
Options: 
- _terminalAPin_ - the pin number that linked to an encoder terminal and linked to external interrupt;
- _terminalBPin_ - the pin number that linked to other encoder terminal. It can be any Digital;
- _intNumber_ - interrupt number. Refer to [AttachInterrupt](www.arduino.cc/en/Reference/AttachInterrupt) for more information;
- _initialValue_ - the number to count begin.

Returns: the value of counter, that changed by incremental encoder.

Note: value of _intNumber_ option presently not used (_intPin_ defines interrupt number) and reserved for future.

Note: Attach of interrupt, that linked to pin where encoder connected, occurs on first calling of the command. The value of the counter increased or decreased by the encoder knob rotation.

     zabbix_get -s 192.168.0.1 -k "incEnc.count[2, 5, 0, 1024]"
     999

####Actuators and indicators
#####portWrite[port, value]
Options: 
- _port_ - a symbolic designation of the I/O port (B,C,D,...);
- _value_ - the value you want to write on I/O port.

Action: state of I/O port (PORTB, PORTC, PORTD, ...) is changed. Nothing happens with some pins on port if its protected (refer to _port\_protect_ array). 

Returns: on success - '1', on fail - '0'. 

Note: that method of pins state changing works faster that serie of _digitalWrite[]_ executions.

Note: Number of ports was defined automatically in _zabbuino.h_ for each Arduino platform. Refer to the _Compilation and setting up_ section to more information.

     zabbix_get -s 192.168.0.1 -k "portWrite[c,21]"
     1
     **pins A0, A3, A5 (belonging to PORTC) simultaneously going to HIGH state**

#####MAX7219.write[dataPin, clockPin, loadPin, intensity, value]
Options: 
- _dataPin_ - the pin on which to output each bit;
- _clockPin_ - the pin to toggle once the dataPin has been set to the correct value;
- _loadPin_ - the pin to load data to MAX7219;
- _intensity_ - display luminosity intensity (0..15);
- _value_ - the data to push on display.

Action: the state of indicator's leds that connected to the MAX7219 is change as _value_ options define.

Returns: on success - '1', on fail - '0'. 

Note: the command currently optimized for use with a LED matrix 8x8, connected to the MAX7219 controller. The command does not make clear the indicator's elements that not affected by the _value_ option. _Value_ option must be specified in the hexadecimal (prefixed with _0x_), its length is limited by the size of the internal buffer. Pins OUTPUT mode must be set in _port\_mode_ array. Nothing happens If pins is protected (refer to _port\_protect_ array).

The rows of the led matrix are filled sequentially using _value_ (for example: 0x6666001818817E00) as follows:

     Row 1  =>  0x66  =>  B01100110  =>  - + + - - + + -
     Row 2  =>  0x66  =>  B01100110  =>  - + + - - + + - 
     Row 3  =>  0x00  =>  B00000000  =>  - - - - - - - -
     Row 4  =>  0x18  =>  B00011000  =>  - - - + + - - -
     Row 5  =>  0x18  =>  B00011000  =>  - - - + + - - -
     Row 6  =>  0x81  =>  B10000001  =>  + - - - - - - +
     Row 7  =>  0x7E  =>  B01111110  =>  - + + + + + + -
     Row 8  =>  0x00  =>  B00000000  =>  - - - - - - - -

Example:

     zabbix_get -s 192.168.0.1 -k "max7219.write[5,6,7,1,0x6666001818817E00]"
     1
