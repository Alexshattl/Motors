# Servo, Stepper and BLDC Motors with ESP32

Nov 27, 2026 · @Alexander Shatalov

The servo gives precise position with the simplest control, the stepper gives open-loop position at low cost, and the BLDC gives the best power and speed in exchange for a more complex driver; the ESP32 handles all three with PWM, STEP/DIR pulses, or three-phase PWM.

## Comparison at a glance

| Feature | Servo (hobby) | Stepper | BLDC (brushless) |
|----|----|----|----|
| What it does best | Move to an angle and hold it | Position in steps without a sensor | Spin fast and efficiently |
| Position | Absolute (0--180° typical), with internal sensor | Relative, in steps (1.8° = 200 steps/rev) | Only with a sensor (Hall or encoder) |
| Feedback | Internal potentiometer, closed loop | Usually none (open loop) | Hall, encoder, or sensorless (back-EMF) |
| Torque | Medium, limited by the gears | High at low speed, drops as rpm rises | High and constant; very good torque-to-weight ratio |
| Speed | Low--medium | Low--medium (torque is lost quickly) | Very high |
| Efficiency | Medium | Low: draws current even when stopped | High |
| Signal from the ESP32 | 1 PWM pin (50 Hz, pulse 1--2 ms) | 2 pins: STEP and DIR (+ EN) to a driver | 1 PWM pin to the ESC, or 3--6 PWM pins to a three-phase driver |
| Intermediate element | None (separate power supply) | Driver (A4988, DRV8825, TMC2209) | ESC or three-phase driver (triple H-bridge) |
| Control complexity | Low | Medium | High (very high with FOC) |
| Approximate cost | Low | Low--medium | Medium--high |
| Typical applications | Robotic arms, rudders, grippers | 3D printers, CNC, cameras | Drones, fans, scooters, gimbals |

## How each motor works

### Servo

A servo is a closed assembly: a small DC motor, a gearbox, a potentiometer (or encoder) attached to the output shaft, and a control board. The ESP32 only sends the desired position: one pulse every 20 ms (50 Hz) whose width, from 1 to 2 ms on most models, sets the angle (≈ 1.5 ms = center). The board compares that command with the potentiometer reading and drives the motor until they match, so the closed loop comes already solved. Industrial servos follow the same principle, but with an AC or BLDC motor, an encoder, and a drive that closes the current, speed, and position loops.

### Stepper

The rotor has teeth or magnets and the stator has two coils (phases A and B in a bipolar motor). Energizing the coils in sequence makes the rotor advance a fixed step: 1.8° in the usual 200-steps-per-revolution motor. A driver receives one pulse on the STEP signal for each step and the direction on DIR. With microstepping the driver splits the current between the two coils and divides each step (1/16, 1/32\...), which gives more resolution and less vibration, not more torque. With no sensor, position is assumed by counting pulses (open loop): if the load exceeds the available torque, the motor loses steps and the ESP32 does not find out. When stopped it holds position at the cost of continuing to draw current.

### BLDC (brushless)

It has permanent magnets on the rotor and three coils on the stator, with no brushes: the commutation that a mechanical commutator performs in a DC motor is done by electronics. To commutate properly the rotor position must be known, which is obtained with Hall sensors, an encoder, or, without a sensor, by measuring the back-EMF of the floating phase. There are two common ways to drive it: 6-step trapezoidal commutation (simple, used by an ESC) and FOC vector control, with sinusoidal currents (smooth torque, better at low speed, but it requires a position sensor and more computation). The result is an efficient, long-life motor with a lot of power per kilogram.

## ESP32 Connection at a Glance

![cadena ESP32 -- driver -- motor · 3 tipos de motor](media/image1.png){width="6.0in" height="3.151784776902887in"}

ESP32 -- driver -- motor chain · 3 motor types

The servo connects directly to a PWM pin; the stepper and the BLDC go through a driver or an ESC with their own power supply. The wiring details for each are in the next three sections.

## Servo with ESP32

The servo needs only one signal pin and its own power supply: the ESP32 generates the 50 Hz PWM signal with its LEDC peripheral, which the ESP32Servo library handles for you.

**Wiring**

- Signal wire (orange or yellow) → an output GPIO, for example GPIO 18.

- Red wire → +5 V (or the servo voltage, normally 4.8--6 V) from an external supply; a servo under load can draw hundreds of mA and must not be powered from the ESP32\'s 3V3 pin.

- Brown or black wire → GND, tied to the ESP32 GND.

- A 470--1000 µF capacitor between +5 V and GND near the servo prevents ESP32 resets caused by voltage dips.

![](media/image5.png){width="6.102362204724409in" height="3.905511811023622in"}

Figure 1. Servo motor with ESP32: signal on GPIO 18, external 5 V supply, capacitor, and common GND.

**Code (Arduino, ESP32Servo library)**

\#include \<ESP32Servo.h\>\
Servo servo;\
void setup() {\
servo.setPeriodHertz(50); // 50 Hz\
servo.attach(18, 500, 2400); // pin, minimum and maximum pulse in µs\
\
void loop() {\
for (int a = 0; a \<= 180; a += 2) { servo.write(a); delay(15); }\
for (int a = 180; a \>= 0; a -= 2) { servo.write(a); delay(15); }\
}

The values 500 and 2400 µs are a starting point: each model has its own real range, so adjust if the servo jitters or hits the end stops. Avoid GPIO 6--11 (flash) and the boot pins 0, 2, 12, and 15 for the signal.

## Stepper with ESP32

The ESP32 never powers the motor: it sends STEP pulses and the DIR direction to a driver (A4988, DRV8825, or TMC2209), which is what drives the coils.

**Wiring**

- ESP32 GPIO 26 → STEP, GPIO 27 → DIR, GPIO 25 → EN (active low) of the driver; ESP32 GND tied to the driver\'s logic GND.

- Driver VMOT/GND → motor supply (typically 12--24 V depending on the driver and motor) with a 47--100 µF electrolytic capacitor as close as possible.

- Motor coils → driver pins 1A/1B and 2A/2B (one pair per coil; identify them with a multimeter measuring resistance).

- Pins MS1--MS3 → set the microstepping (for example 1/16). Adjust the driver\'s current limit with its potentiometer (Vref) before loading the motor.

- Never connect or disconnect the motor while the driver is powered: it can be damaged.

![](media/image4.png){width="6.102362204724409in" height="4.119094488188976in"}

Figure 2. NEMA 17 stepper with STEP/DIR driver (A4988/DRV8825/TMC2209) and ESP32.

**Code (FastAccelStepper library)**

FastAccelStepper generates the pulses with ESP32 hardware peripherals, so it maintains acceleration without loading the CPU or blocking the program.

\#include \"FastAccelStepper.h\"\
\
FastAccelStepperEngine engine = FastAccelStepperEngine();\
FastAccelStepper \*stepper = NULL;\
\
void setup() {\
engine.init();\
stepper = engine.stepperConnectToPin(26); // STEP\
stepper-\>setDirectionPin(27); // DIR\
stepper-\>setEnablePin(25); // EN\
stepper-\>setAutoEnable(true);\
stepper-\>setSpeedInHz(2000); // steps per second\
stepper-\>setAcceleration(4000); // steps per second²\
}\
\
void loop() {\
stepper-\>move(3200); // 1 revolution = 200 steps × 16 (1/16 microstepping)\
delay(2000);\
stepper-\>move(-3200);\
delay(2000);\
}

If you use a TMC2209 you can configure it over UART (current, microstepping, StealthChop silent mode) with the TMCStepper library, but it also works with just STEP and DIR.

## BLDC with ESP32

A BLDC is not driven from a single pin: it needs an ESC (speed controller) or a three-phase driver that commutates the three phases. There are two paths depending on what you are looking for.

### Option A: with an ESC (the simplest)

This is the setup used in drones and RC aircraft. The ESC receives the same signal as a servo (50 Hz, 1000 to 2000 µs pulse = 0 to 100% power) and handles the commutation.

- ESC signal → ESP32 GPIO 18; ESC GND tied to the ESP32 GND.

- Battery (LiPo) → ESC power input; the ESC\'s three phase wires → the motor (if it spins backwards, swap any two).

- The ESC must be \"armed\" by sending the minimum (1000 µs) for a few seconds at power-up. Always test without a propeller.

![](media/image3.png){width="6.102362204724409in" height="3.905511811023622in"}

Figure 3. BLDC with ESP32 (option A): signal to an ESC with common GND and 3S LiPo power.

\#include \<ESP32Servo.h\>\
\
Servo esc;\
\
void setup() {\
esc.setPeriodHertz(50);\
esc.attach(18, 1000, 2000);\
esc.writeMicroseconds(1000); // arming: throttle at minimum\
delay(3000);\
}\
\
void loop() {\
esc.writeMicroseconds(1200); // \~20% power\
delay(5000);\
esc.writeMicroseconds(1000); // stopped\
delay(3000);\
}

### Option B: custom control with FOC (SimpleFOC)

For robots, gimbals, or homemade servos with smooth torque, the ESP32 generates three PWM signals to a three-phase driver (for example DRV8313, DRV8305, or a SimpleFOCShield board) and reads position with a magnetic sensor (AS5600, AS5048) or with the motor\'s Hall sensors. The SimpleFOC library (Arduino-FOC) implements vector control and works on the ESP32.

- GPIO 25, 26, 27 → driver inputs IN1, IN2, IN3; GPIO 33 → EN.

- Driver power supply (for example 12 V) and the driver\'s three phases → motor.

- Position sensor → ESP32 I2C or SPI (for closed-loop control).

![](media/image2.png){width="6.102362204724409in" height="4.173228346456693in"}

Figure 4. BLDC with ESP32 (option B): three-phase driver, AS5600 encoder, and FOC control with SimpleFOC.

Test first in open loop, without a sensor, to check the wiring and pole count:

\#include \<SimpleFOC.h\>\
\
BLDCMotor motor = BLDCMotor(7); // motor pole pairs\
BLDCDriver3PWM driver = BLDCDriver3PWM(25, 26, 27, 33); // IN1, IN2, IN3, EN\
\
void setup() {\
driver.voltage_power_supply = 12; // supply V\
driver.init();\
motor.linkDriver(&driver);\
motor.voltage_limit = 3; // V applied to the motor (start low)\
motor.controller = MotionControlType::velocity_openloop;\
motor.init();\
}\
\
void loop() {\
motor.move(5); // 5 rad/s\
}

For closed loop, add the sensor (motor.linkSensor), motor.initFOC() in setup() and motor.loopFOC() on every pass of loop(). The pole pairs and the voltage limit are set according to the motor datasheet. Espressif also publishes BLDC control components with and without sensors for the ESP32.

## Advantages and disadvantages

### Servo

- Advantages: single-pin control; closed loop and gearbox are built in; holds position with good torque; cheap and easy to find.

- Disadvantages: limited range (normally 0--180° except continuous-rotation types); modest speed and power; gears that wear and have backlash; the internal motor is not accessible.

### Stepper

- Advantages: repeatable positioning without sensors; high holding torque when stopped; pulse control that is very easy to automate; continuous rotation with no angle limit; ideal for 3D printers and CNC.

- Disadvantages: can lose steps without the ESP32 detecting it; torque drops at high rpm; draws current even when stopped and heats up; vibration and noise without microstepping; resonances at certain speeds.

### BLDC

- Advantages: the highest efficiency and power-to-weight ratio; very high speeds; long life since it has no brushes; with FOC it gives smooth, quiet torque and can replace a servo.

- Disadvantages: needs an ESC or a three-phase driver; FOC commissioning is complex (poles, direction, sensor alignment); without a sensor, low-speed startup is mediocre; higher total cost.

### ESP32 Limitations Worth Remembering

- Its output pins are 3.3 V and deliver little current: never connect a motor directly to a GPIO.

- Always power the motor from a separate supply and tie the grounds together.

- Avoid GPIO 6--11 (flash) and watch the boot pins (0, 2, 12, 15) and the input-only pins (34--39).

- If you use WiFi or Bluetooth while controlling the motor, leave time-critical pulses to hardware peripherals (LEDC, MCPWM, RMT) and not to software loops.

## Which to choose by application

| You need... | Choose | Why |
|----|----|----|
| Move something to a specific angle with the simplest setup (gripper, hatch, rudder) | Servo | One PWM pin and closed loop already included |
| Position with precision and repeatability at low cost (3D printer, CNC, camera, dispenser) | Stepper | Pulse control, no sensor, good torque at low speed |
| High speed or power, or battery efficiency (drone, fan, pump, scooter) | BLDC with ESC | High efficiency and long life with simple control |
| A custom servo with smooth, quiet torque (robot, gimbal, collaborative arm) | BLDC with FOC | Position, speed, and torque control with a sensor |
| A Learning Setup with the ESP32 | Servo first, then stepper and BLDC | Increasing complexity: PWM, STEP/DIR pulses, and three-phase control |

## Sources consulted

- [Espressif · Servo (esp-iot-solution)](https://docs.espressif.com/projects/esp-iot-solution/en/latest/motor/servo.html): 50 Hz signal and 500 to 2500 µs pulses for 0--180°.

- [FastAccelStepper (wiki)](https://github.com/gin66/FastAccelStepper/wiki): pulse generation with RMT, MCPWM/PCNT, or I2S; setSpeedInHz, setAcceleration and move.

- [Arduino-FOC / SimpleFOC](https://github.com/askuric/Arduino-FOC): ESP32 compatible; speed, angle, torque, and open-loop control modes.

- [Espressif · Brushless motor solution](https://docs.espressif.com/projects/esp-techpedia/en/latest/esp-friends/solution-introduction/bldc/bldc-solution.html) and [ESP SimpleFOC](https://docs.espressif.com/projects/esp-iot-solution/en/latest/motor/foc/esp_simplefoc.html): BLDC control components for the ESP32 (only seen in search results, not opened).

The wiring values (voltages, capacitors, pins) and the general figures for each motor type are approximate and come from common practice, not from these pages: always check the datasheet of your motor and your driver.
