A few weeks ago I bought two of these cheap "I2C OLED 0.96 inch displays" on eBay. Since it took me a while to get them up and running, i want to share my findings with you. I will give three example sketches, each using a different library (Adafruit, u8g and smart components).

[Go here if you want to connect the SSD1306 to an ESP8266](https://github.com/jandelgado/NodeMCU/wiki/SSD1306-based-OLED-connected-to-ESP8266).

## This is how the display looks like
<img src="https://github.com/pacodelgado/arduino/blob/master/images/ssd1306.jpg" alt="OLED connected to Arduino" height=300>
<img src="https://github.com/pacodelgado/arduino/blob/master/images/ssd13006_back.jpg" alt="Back side of OLED" height=300>

Although it was sold as an I2C display, it turned out that it operates as an SPI device by default. If you look at the back side, you can see that it is in 4-wire [SPI](http://en.wikipedia.org/wiki/Serial_Peripheral_Interface_Bus) mode. I2C operation will be researched in another post later.

## Specification
  * Display technology: OLED
  * Size: 0.96"
  * Resolution: 128x64
  * Protocol: SPI
  * Power supply range: 3V-5V
  * Chipset: SSD1306, [Datasheet](https://www.adafruit.com/datasheets/SSD1306.pdf)
  
## PIN name confusion
The display has the following pins: GND, VCC, D0, D1, RES, DC, CS. Since pin names are often named differently, i will give an overview of commonly used names for refernce:

| Pin  | Alternate Names |Description  |
|------|:---------------:|------------:|
| VCC  |                 |Power supply |
| GND  |                 |Ground       |
| D0   | SCL,CLK,SCK     |Clock        |
| D1   | SDA,MOSI        |Data         |
| RES  | RST,RESET       |Rest         |
| DC   | A0              |Data/Command |       
| CS   |                 |Chip Select  |       

## Working sketches
### Sketch using Adafruit library
Wiring used in the Sketch:

|Display | Arduino Pin|
|------- | -----------|
|D0      | 12|
|D1      | 11|
|CS      | 8|
|DC      | 9|
|RES     | 10|

* Sketch: https://github.com/pacodelgado/arduino/tree/master/ssd1306_sample_adafruit
* Libraries: https://github.com/adafruit/Adafruit_SSD1306 and https://github.com/adafruit/Adafruit-GFX-Library

### Sketch using u8g
The sketch uses the same wiring as in the Adafruit example.
* Sketch: https://github.com/pacodelgado/arduino/tree/master/ssd1306_sample_u8g

### Smart Components sketch
Wiring for sketch:

|Display | Arduino Pin|
|------- | -----------|
|D0      | 10|
|D1      | 9|
|CS      | GND|
|DC      | 11|
|RES     | 13|

 * [Visit homepage](http://smart-prototyping.com/OLED-0.96inch-12864-display-module-blue.html)
 * The sketch can be found on this side: [Smart Componets OLED sketch](http://smart-prototyping.com/image/data/2_components/Arduino/100952%20OLED%200.96inch%2012864%20display%20module%20blue/OELD.txt)