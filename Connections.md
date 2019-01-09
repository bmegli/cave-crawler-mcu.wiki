The default pinout (may be changed in the code)

## RPLIDAR

| Role        |  Teensy 3.5  |  RPLIDAR  A3  | DFR0205       |
|-------------|--------------|---------------|---------------|
| UART TX     |  1 (Serial1) | green (RX) ?  |        -      |
| UART RX     |  0 (Serial1) | yellow (TX) ? |       -       |
| Motor speed | 2 (PWM)      | blue (MOTOCTL)|  -            |
| Ground      | -            | black (GND)   |   4 (GND)     |
| 5V          | -            |  red (VCC)    |  3 (Vout)     |

- [DFR0205](https://www.dfrobot.com/product-752.html) is step down DC-DC Power Module 25W
- I don't remember if TX and RX should not be reversed
## XV11 LIDAR

### Data

| Role            | Teensy 3.5    |  XV11LIDAR | 
|-----------------|---------------|------------|
| UART TX         |  10 (Serial2) |            | 
| UART RX         |  9 (Serial2)  |            | 
| 5V              |               |            | 
| Lidar GND       |               |            |

### Motor

| Role            | Teensy 3.5    |  XV11LIDAR | DRV8833   | 
|-----------------|---------------|------------|-----------|
| LiPo - (gnd)    | -             |            |           |
| LiPo +          | -             |            |           |
| Motor speed     |               |            |           |


- [DRV8833](https://www.adafruit.com/product/3297) is two channel PWM motor controller
- LiPo is main battery, nominally 7.4V, I use two 2S batteries connected in parallel (custom 2P2S)

