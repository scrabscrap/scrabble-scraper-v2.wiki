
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

![Pin Layout](./assets/images/pin-layout.png)
