# Parts list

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
  used sizes: 20 x 20 with 5mm Nut; 2 * 50cm; 8 * 30cm; M4 screws

# Raspberry PI GPIO Connections

<img src="./assets/images/pin-layout.png" height="500px" alt="PIN Layout">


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

# ScrabScrap Case

:wrench: in progress

# Camera Case 3D Model

:wrench: in progress

# Connecting the Camera

![Camera-connector](./assets/images/camera-connector.png)

Camera connector (image source: raspberrypi.com)

The ribbon cable for the camera is fixed in a clamping rail.
Remove the clamp from the connector and carefully slide the ribbon cable in.
When using the ribbon cable, please make sure beforehand that the contact strips
are not damaged or bent. In this case, replace the ribbon cable.

The blue marking must point in the direction of the clamping rail during installation.

