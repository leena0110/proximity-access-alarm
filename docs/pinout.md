# Pin Connections

| Component        | Pin/Label | STM32F401CCU6 Pin | Function              |
|------------------|-----------|-------------------|-----------------------|
| HC-SR04 Sensor   | VCC       | 3.3V              | Power Supply          |
|                  | GND       | GND               | Common Ground         |
|                  | TRIG      | PA1               | Trigger Pulse Output  |
|                  | ECHO      | PA2               | Echo Input            |
| I²C LCD          | VCC       | 3.3V              | Power Supply          |
|                  | GND       | GND               | Common Ground         |
|                  | SDA       | PB7               | I²C Data Line         |
|                  | SCL       | PB6               | I²C Clock Line        |
| Active Buzzer    | +         | PA3               | Sound Alert Output    |
|                  | -         | GND               | Common Ground         |
| Red LED          | Anode     | PB1 (via 220Ω)    | Alarm Indicator       |
| Green LED        | Anode     | PB0 (via 220Ω)    | Safe Indicator        |