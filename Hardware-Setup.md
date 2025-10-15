# Parts List

* [Raspberry PI 3](https://www.raspberrypi.com/products/raspberry-pi-3-model-b/)
* [Raspberry PI Camera (AZDelivery Camera for Raspberry Pi) v1.3](https://www.az-delivery.de/products/raspberrykamerav1-3)
* [Connection  cable Raspberry PI Camera](https://www.az-delivery.de/products/200cm-ersatz-flexkabel-fur-raspberry-pi-kamera-und-das-raspberry-pi-display)
* [Button with LED Green/Yellow/red (EG STARTS 10x neue LED beleuchtet Arcade-Tasten mit Mikroschalter Mame Multicade)](https://www.amazon.de/gp/product/B01N549IDL)
* Switch Green
* Switch Red
* Switch Yellow, Black, Blue
* [2 * Display (AZDelivery 5 x 0,96 Zoll OLED Display I2C SSD1306 Chip 128 x 64 Pixel)](https://www.az-delivery.de/products/0-96zolldisplay)
* [RTC (AZDelivery Real Time Clock RTC DS3231 I2C)](https://www.az-delivery.de/products/ds3231-real-time-clock)
* [Camera Extender](https://www.berrybase.de/kamerakabelverbinder-fuer-raspberry-pi-15-pin-zu-15-pin)
* Cables & connectors
* [T-slot structural framing](https://en.wikipedia.org/wiki/T-slot_structural_framing)  
  Used sizes: 20 x 20 with 5mm Nut; 2 * 50cm; 8 * 30cm; M4 screws

# Case Redesign 
* [Mini Push Button](https://www.amazon.de/dp/B07Q73PXYL)
* [AZDelivery 1,3 Zoll OLED Display I2C SSH1106 Chip 128 x 64 Pixel](https://www.amazon.de/dp/B07V9SLQ6W)
* [GeeekPi Micro Connectors Raspberry Pi 40-pin GPIO 1 to 2 Expansion Board 2 x 20-pin Strip Dual Male Header Double Row Straight GPIO Connector Pin Header](https://www.amazon.de/dp/B08C4S8NPH)
* [Adafruit CSI oder DSI Cable Extender Thingy](https://www.amazon.de/dp/B07M7VLSYW)

# Raspberry PI GPIO Connections

<img src="./assets/images/pin-layout.png" height="500px" alt="PIN Layout">

## Case Version 1

Pin | GPiO | Function | Target                         | | Pin | GPiO | Function | Target
----|------|----------|--------------------------------|-|-----|------|----------|-----
1   | 3V3  | I2C      | OLED1 vcc / RTC vcc            | | 2   | 5V   |          |
3   | SDA.1| I2C /SDA | OLED1 sda / RTC sda            | | 4   | 5V   |          |
5   | SCL.1| I2C /SCL | OLED1 scl / RTC scl            | | 6   | Gnd  | I2C /Gnd | OLED1 Gnd / RTC Gn
7   | 4    |          |                                | | 8   | 14   |          |
9   | Gnd  | B yellow | button/led Gnd                 | | 10  | 15   |          |
11  | 17   | B yellow | button yellow                  | | 12  | 18   |          |
13  | 27   | L yellow | led yellow                     | | 14  | Gnd  | B red    | button/led Gnd
15  | 22   |          |                                | | 16  | 23   | B red    | button red
17  | 3V3  | Pwr      | Pwr (3*) => OLED, OLED, RTC    | | 18  | 24   | L red    | led red
19  | 10   |          |                                | | 20  | Gnd  | S red    | switch Gnd
21  | 9    |          |                                | | 22  | 25   | S red    | switch
23  | 11   |          |                                | | 24  | 8    |          |
25  | Gnd  | Pwr      | Gnd (3*) => OLED, OLED, RTC    | | 26  | 7    |          |
27  | ID SD|          |                                | | 28  | ID SC|          |
29  | 5    | I2C SDA  | OLED2                          | | 30  | Gnd  | S green  | switch Gnd
31  | 6    | I2C SCL  | OLED2                          | | 32  | 12   | S green  | switch
33  | 13   | S yellow | switch yellow => Access Point  | | 34  | Gnd  | B green  | button/led Gnd
35  | 19   | S black  | switch black => reset          | | 36  | 16   | B green  | button green
37  | 26   | S blue   | switch blue  => reboot         | | 38  | 20   | L green  | led green
39  | Gnd  | B blk,bl | switch black/blue Gnd          | | 40  | 21   |          |

Legend:  
B = Button, L = LED, S = Switch

> [!IMPORTANT]
> The built-in LEDs of the button do not require a resistor. If these are replaced, a suitable resistor must be added.

## Case Version 2

Pin | GPIO| Function   | Cable  | Pin | GPIO| Function     | Cable  |#| Pin  | GPIO|            | Cable  | Pin  | GPIO| Function   | Cable  |
----|-----|------------|--------| ----|-----|--------------|--------|-|------|-----|------------|--------|------|-----|------------|--------|
1   | 3V3 | I2C RTC P  | red    | 2   | /5V |              |        |#| 1a   | 3V3 | I2C OLED P | red    | 2a   | /5V |            |        |
3   | 02  | I2C SDA    | white  | 4   | /5V |              |        |#| 3a   | 02  | I2C SDA    | orange | 4a   | /5V |            |        |
5   | 03  | I2C SDL    | brown  | 6   | G   | I2C RTC G    | black  |#| 5a   | 03  | I2C SDL    | yellow | 6a   | G   | I2C OLED G | brown  |
7   |     |            |        | 8   |     |              |        |#| 7a   |     |            |        | 8a   |     |            |        |
9   | /G  |            |        | 10  |     |              |        |#| 9a   | G   | B yellow G | brown  | 10a  |     |            |        |
11  |     |            |        | 12  |     |              |        |#| 11a  | 17  | B yellow   | red    | 12a  |     |            |        |
13  |     |            |        | 14  | G   | B red G      | green  |#| 13a  | 27  | L yellow   | orange | 14a  | G   | L yellow G | yellow |
15  |     |            |        | 16  | 23  | B red        | yellow |#| 15a  |     |            |        | 16a  |     |            |        |
17  |/3V3 |            |        | 18  | 24  | L red        | orange |#| 17a  | 3V3 | I2C OLED P | red    | 18a  |     |            |        |
19  |     |            |        | 20  | G   | L red G      | red    |#| 19a  |     |            |        | 20a  | G   | S red G    | brown  |
21  |     |            |        | 22  |     |              |        |#| 21a  |     |            |        | 22a  | 25  | S red      | red    |
23  |     |            |        | 24  |     |              |        |#| 23a  |     |            |        | 24a  |     |            |        |
25  | /G  |            |        | 26  |     |              |        |#| 25a  | G   | I2C OLED G | brown  | 26a  |     |            |        |
27  |     |            |        | 28  |     |              |        |#| 27a  |     |            |        | 28a  |     |            |        |
29  |     |            |        | 30  | G   | L green G    | gray   |#| 29a  | 05  | I2C SDA    | orange | 30a  | G   | S green G  | blue   |
31  |     |            |        | 32  |     |              |        |#| 31a  | 06  | I2C SDL    | yellow | 32a  | 12  | S green    | green  |
33  |     |            |        | 34  | G   | B green G    | purple |#| 33a  | 13  | S black    | black  | 34a  | G   | S black G  | white  |
35  |     |            |        | 36  | 16  | B green      | blue   |#| 35a  | 19  | S yellow   | yellow | 36a  |     |            |        |
37  | 26  | S white    | blue   | 38  | 20  | L green      | green  |#| 37a  |     |            |        | 38a  |     |            |        |
39  | G   | S white G  | purple | 40  |     |              |        |#| 39a  | G   | S yellow G | orange | 40a  |     |            |        |

Legend:  
B = Button, L = LED, S = Switch  
G = Ground, / = not used

```
Dupont Connector

  3x2 RTC               (Pin: 1, 3, 5, 6)
  2x1 Switch white      (Pin: 37, 39)
  4x1 Button/LED red    (Pin: 14, 16, 18, 20)
  5x1 Button/LED green  (Pin: 30, 34, 36, 38)
  3x2 OLED Display      (Pin: 1a, 3a, 5a, 6a)
  3x2 Button/LED yellow (Pin: 9a, 11a, 13a, 14a)
  6x1 OLED Display      (Pin: 17a, 25a, 29a, 31a)
  3x1 ^^
  3x1 Switch yellow     (Pin: 35a, 39a)
  2x1 Switch red        (Pin: 20a, 22a)
  2x1 Switch green      (Pin: 30a, 32a)
  2x1 Switch black      (Pin: 33a, 34a)

```        

> [!IMPORTANT]
> The built-in LEDs of the button do not require a resistor. If these are replaced, a suitable resistor must be added.

## OLED Connection (display 1 - green)

| OLED | Raspberry PI          |
|------|-----------------------|
| SDA  | RPI PIN 3 (GPIO 2)    |
| SCL  | RPI PIN 5 (GPIO 2)    |
| VCC  | RPI PIN 1 (GPIO 3V3)  |
| Gnd  | RPI PIN 6 (GPIO Gnd)  |

## OLED Connection (display 2 - red)

| OLED | Raspberry PI          |
|------|-----------------------|
| SDA  | RPI PIN 29 (GPIO 5)   |
| SCL  | RPI PIN 31 (GPIO 6)   |
| VCC  | RPI PIN 17 (GPIO 3V3) |
| Gnd  | RPI PIN 25 (GPIO Gnd) |

## RTC Connection

The RTC is connected parallel to OLED1.

| RTC  | Raspberry PI          |
|------|-----------------------|
| SDA  | RPI PIN 3 (GPIO 13)   |
| SCL  | RPI PIN 5 (GPIO 19)   |
| VCC  | RPI PIN 1 (GPIO 3V3)  |
| Gnd  | RPI PIN 6 (GPIO Gnd)  |

# Circuit diagram

<img src="./assets/images/circuit-diagram.png" height="500px" alt="Circuit Diagram">


# Frame

:wrench: in progress

# ScrabScrap Case Version 2

## Case Components

<img src="./assets/images/case-1.jpeg" height="500px" alt="Wooden case components">

*Wooden case components*

Dimensions
* 1 * 360 x 130 mm - Top
* 2 * 360 x 30 mm - Front / Back ( 20° )
* 1 * 360 x 120 mm - Bottom
* 2 * 30/70 x 125 mm - Side


<img src="./assets/pdf/ScrabScrap_Skizze.png" height="500px" alt="Wooden case sketch">

*Wooden case sketch*

## Downloads

- [Case as sketch (PDF)](./assets/pdf/ScrabScrap_Skizze.pdf)
- [Case as Affinity Designer](./assets/pdf/ScrabScrap.apub)
- [Case as Adobe Illustrator](./assets/pdf/ScrabScrap.ai)
- [Case as PDF A3](./assets/pdf/ScrabScrap_A3.pdf)
- [Case as PDF small file size](./assets/pdf/ScrabScrap_Web.pdf)


## Cable management

<img src="./assets/images/wiring.jpeg" height="500px" alt="General cable management">

*General cable management*

## Cable Management in the Case

<img src="./assets/images/case-2.jpeg" height="500px" alt="Wiring layout inside the case">

*Wiring layout inside the case*


## Front view

<img src="./assets/images/case-front.jpeg" height="300px" alt="Front view">

*Front view*

## Side view

<img src="./assets/images/case-side.jpeg" height="300px" alt="Front view">

*Side view*

## Rear view

<img src="./assets/images/case-rear.jpeg" height="300px" alt="Rear view">

*Rear view*


# Camera Case 3D Model

:wrench: in progress

# Connecting the Camera

![Camera-connector](./assets/images/camera-connector.png)

Camera connector (image source: raspberrypi.com)

The camera’s ribbon cable is secured using a clamp.

To install it:
1.	Open the clamp on the connector.
2.	Gently slide in the ribbon cable.
3.	Make sure the contact strips are not damaged or bent. If they are, replace the cable.
4.	The blue side of the ribbon must face the clamping rail during installation.
