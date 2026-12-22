# Two-Wheeled Self-Balancing Robot

I built this robot around an ESP32-S3 and an MPU6050. When the robot starts to tip forward, the wheels roll forward to catch it.

I added Bluetooth so I could tune the PID gains from my phone without uploading the code after every change.

<p align="center">
  <img src="images/self-balancing-robot.jpg" width="320" alt="Two-wheeled robot prototype with the ESP32-S3, batteries and wiring mounted between the wheels">
</p>

## Features

- PID balance control with an adjustable target angle
- Forward, reverse and differential steering commands over Bluetooth Low Energy (BLE)
- Live tuning with feedback on tilt, pitch rate and controller gains
- Automatic motor cutoff when the tilt error exceeds 45° in either direction

## Hardware

| Component | Connection on the ESP32-S3 |
| --- | --- |
| MPU6050 | SDA on GPIO 13, SCL on GPIO 14 |
| Motor driver, left channel | IN1 on GPIO 35, IN2 on GPIO 36 |
| Motor driver, right channel | IN3 on GPIO 37, IN4 on GPIO 38 |

Each channel drives one wheel. The left and right motor offsets can be adjusted separately in [config.h](config.h).

## Control strategy

```mermaid
flowchart TD
    Phone[Phone over BLE] -->|Target tilt| Balance[Balance PID]
    Phone -->|Target yaw rate| Turn[Steering controller]
    IMU[MPU6050] -->|Tilt and pitch rate| Balance
    IMU -->|Yaw rate| Turn
    Balance --> Mix[Combine wheel commands]
    Turn --> Mix
    Mix -->|Left and right PWM| Robot[Motors and chassis]
    Robot -->|Body motion| IMU
```

### Balance

I set the initial balance angle to 1.2°. Each time through the loop, the controller calculates the tilt error $e$ and the balance command $u$.

$$
e = \theta_y - \theta_{\mathrm{target}}, \qquad
u = K_p e + K_i I + K_d \omega_y
$$

The default gains are $K_p = 14$, $K_i = 0.2$ and $K_d = 0.6$. I use the gyro's pitch rate $\omega_y$ for the derivative term. The integral $I$ sums the error once per loop, so its effect depends on the loop rate. I limit the sum to ±1000.

### Driving and steering

Sending `a` shifts the target angle from 1.2° to 9.2°. The wheels follow the lean. Without wheel speed feedback, the robot can't hold a specific speed.

The steering correction is proportional to the difference between the measured and requested yaw rates. The motor driver subtracts this correction on the left and adds it on the right.

For example, a balance command of 30 becomes 75 on both wheels after the 45-count motor offset. A steering correction of 10 then gives **65 on the left and 85 on the right**. Both PWM outputs are limited to ±255.

## Software architecture

[final.ino](final.ino) ties the modules together. Each `.*` entry below represents a header and a C++ source file.

```text
final/
├── final.ino              Setup and main control loop
├── config.h               Pin assignments and motor offsets
├── Imureader.*            MPU6050 calibration and readings
├── BalanceController.*    Tilt PID
├── Turncontroller.*       Yaw rate control
├── MotorDriver.*          Left and right motor outputs
├── blueuart.*             BLE connection and messages
└── commandcontrol.*       Phone commands and tuning
```

## Getting started

1. Put the source files in a folder called `final` and open `final.ino` in the Arduino IDE.
2. Select your ESP32-S3 board and install `MPU6050_tockn` and `NimBLE-Arduino`.
3. Check the wiring against [config.h](config.h), then upload the sketch. Keep the robot still while the gyroscope calibrates.

### Bluetooth controls

Connect to `ESP32S3-BLE` in a BLE app. Write one character at a time as text to the RX characteristic ending in `90ac`. Enable notifications on TX (`90ad`) to see the updated settings after each command.

| Command | Action |
| --- | --- |
| `a` / `b` | Set the target tilt to 9.2° / −6.8° |
| `s` | Restore the 1.2° balance angle |
| `l` / `r` | Set the target yaw rate to +300°/s or −300°/s |
| `n` | Set the target yaw rate to zero |
| `u` / `d` | Raise or lower the target tilt by 0.2° |
| `0` / `1` | Increase or decrease $K_p$ by 1 |
| `2` / `3` | Increase or decrease $K_i$ by 0.1 |
| `4` / `5` | Increase or decrease $K_d$ by 0.1 |
| `6` / `7` | Increase or decrease the steering gain by 0.1 |
| `p` | Clear the integral term |

**The steering gain starts at zero.** Send `6` once before trying `l` or `r`. To return to the default tilt and yaw targets, send `s` and `n` separately. Disconnecting Bluetooth leaves the last targets in place.
