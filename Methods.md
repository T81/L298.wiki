# Contents
- [General](https://github.com/T81/L298/wiki/Methods#general)
  - [`void L298()`](https://github.com/T81/L298/wiki/Methods#void-l298)
  - [`void begin(unsigned char enable, unsigned char inputA, unsigned char inputB)`](https://github.com/T81/L298/wiki/Methods#void-beginunsigned-char-enable-unsigned-char-inputa-unsigned-char-inputb)

- [Basic functionality](https://github.com/T81/L298/wiki/Methods#basic-functionality)
  - [`void brake(bool state)`](https://github.com/T81/L298/wiki/Methods#void-brakebool-state)
  - [`void coast()`](https://github.com/T81/L298/wiki/Methods#void-coast)
  - [`void setSpeed(unsigned char speed)`](https://github.com/T81/L298/wiki/Methods#void-setspeedunsigned-char-speed)
  - [`void setDirection(bool direction)`](https://github.com/T81/L298/wiki/Methods#void-setdirectionbool-direction)
  - [`bool getDirection()`](https://github.com/T81/L298/wiki/Methods#bool-getdirection)
  - [`bool isRunning()`](https://github.com/T81/L298/wiki/Methods#bool-isrunning)
  - [`bool isCoasting()`](https://github.com/T81/L298/wiki/Methods#bool-isrunning)
  - [`bool isBrakeOn()`](https://github.com/T81/L298/wiki/Methods#bool-isbrakeon)
  - [`unsigned char getSpeed()`](https://github.com/T81/L298/wiki/Methods#unsigned-char-getspeed)

- [Acceleration functionality](https://github.com/T81/L298/wiki/Methods#acceleration-functionality)
  - [`void update()`](https://github.com/T81/L298/wiki/Methods#void-update)
  - [`void setSpeed(unsigned char speed)`](https://github.com/T81/L298/wiki/Methods#void-setspeedunsigned-char-speed-extends-methods-basic-functionality)
  - [`setAccelerationTime(unsigned long milliSeconds)`](https://github.com/T81/L298/wiki/Methods#void-setaccelerationtimeunsigned-long-milliseconds)
  - [`bool isAccelerating()`](https://github.com/T81/L298/wiki/Methods#bool-isaccelerating)

- [Limits functionality](https://github.com/T81/L298/wiki/Methods#limits-functionality)
  - [`void setLimitPins(unsigned char limitCWpin, unsigned char limitCCWpin)`](https://github.com/T81/L298/wiki/Methods#void-setlimitpinsunsigned-char-limitcwpin-unsigned-char-limitccwpin)
  - [`void limitsConfiguration(unsigned char pullup)`](https://github.com/T81/L298/wiki/Methods#void-limitsconfigurationunsigned-char-pullup)
  - [`bool checkCollision(bool limit)`](https://github.com/T81/L298/wiki/Methods#bool-checkcollisionbool-limit)

- [Current functionality](https://github.com/T81/L298/wiki/Methods#current-functionality)
  - [`void configCurrentSense(unsigned char currentPin, double supplyVoltageMax, double senseResistor)`](https://github.com/T81/L298/wiki/Methods#void-configcurrentsenseunsigned-char-currentpin-double-supplyvoltagemax-double-senseresistor)
  - [`double getCurrent()`](https://github.com/T81/L298/wiki/Methods#double-getcurrent)
  - [`bool checkOvercurrent()`](https://github.com/T81/L298/wiki/Methods#bool-checkovercurrent)
  - [`double maxcurrent()`](https://github.com/T81/L298/wiki/Methods#double-maxcurrent)
  - [`void resetCurrent()`](https://github.com/T81/L298/wiki/Methods#void-resetcurrent)

## General
### `void L298()`
Instantiates an L298 object

```C++
L298() motor;
```

Even though the L298 IC supports two motors, the library does not has this constrain.

Using for example two L298 ICs with three motors

```C++
L298() motorX;
L298() motorY;
L298() motorZ;
```

or by declaring an array of instances

```C++
const int numberOfMotors = 3;

L298 motor[numberOfMotors] = {
    L298(),
    L298(),
    L298()
};

```


### `void begin(unsigned char enable, unsigned char inputA, unsigned char inputB)`
Run once in `Setup()` loop.

Select which Arduino pins are connected to IC's `Enable`, `Input 1` and `Input 2` pins, respectively.

`Enable` pin should be a **PWM** capable pin.

Configures the pins, sets direction to `CW` and [coasts](https://github.com/T81/L298/wiki/Methods#void-coast) the motor.

```C++
motor.begin(2, 3, 4);
```

or if an array of instances has been previously declared

```C++
for (int thisMotor = 0; thisMotor < numberOfMotors; thisMotor++) {
   motor[thisMotor].begin();
}
```


## Basic functionality
### `void brake(bool state)`
If state is `ON` the motor brakes and the `MOTOR_BRAKE` status flag, returned by [`isBrakeOn()`](https://github.com/T81/L298/wiki/Methods#bool-isbrakeon) method, is **set**.

Every other command is **discarded** unless the user explicitly calls the function with the `OFF` literal.

When called with the `OFF` literal, the motor gets in **coast** mode, the `MOTOR_BRAKE` status flag is **cleared** and the motor functionality is restored.

```C++
motor.brake(ON);  // engages motor brake
motor.brake(OFF); // releases motor brake
```


### `void coast()`
It allows the motor to coast and **sets** the `COAST` status flag, returned by [`isCoasting()`](https://github.com/T81/L298/wiki/Methods#bool-iscoasting) method.

Coast is described in the datasheet as **Free Running Motor Stop**

Motor **brake** should be **OFF** in order to **coast**.

```C++
motor.coast();
```


### `void setSpeed(unsigned char speed)`
`speed` parameter sets the speed of of the motor by changing the duty cycle of `enable` pin.

It accepts values between **0 - 255**, mapped to **0% - 100%** speed, respectively.

Clears the `RUNNING` status flag, return by [isRunning()](isRunn) method, if `speed` = 0

Sets the `RUNNING` status flag, return by [isRunning()](isRunn) method, if `speed` > 0

```C++
motor.setSpeed(127); // set motor speed to 50%
```

Functionality of `setSpeed` method is expanded
- if [acceleration functions](https://github.com/T81/L298/wiki/Methods#acceleration-functionality) are enabled
- if [limits functions](https://github.com/T81/L298/wiki/Methods#limits-functionality) are enabled


### `void setDirection(bool direction)`
`direction` parameter accepts the following literals:
- `CW`
- `CCW`
- `FORWARD`
- `BACKWARDS`
- `UP`
- `DOWN`
- `LEFT`
- `RIGHT`

Clears the `DIRECTION`status flag, returned by [`getDirection()`](https://github.com/T81/L298/wiki/Methods#bool-getdirection), method in case of `CW`, `BACKWARDS`, `DOWN` or `LEFT`

Sets the `DIRECTION` status flag, returned by [`getDirection()`](https://github.com/T81/L298/wiki/Methods#bool-getdirection), in case of `CCW`, `FORWARD`, `UP` or `RIGHT`

```C++
motorX.setDirection(FORWARD);
motorY.setDirection(DOWN);
motorZ.setDirection(RIGHT);
```


### `bool getDirection()`
Returns `true` if direction is set either to `CCW`, `FORWARD`, `UP` or `RIGHT`

Returns `false` if direction is set either to `CW`, `BACKWARDS`, `DOWN` or `LEFT`

```C++
motor.getDirection();
```


### `bool isRunning()`
Returns `true` if motor is running, `false` otherwise.

```C++
motor.isRunning();
```


### `bool isCoasting()`
Returns `true` if motor is coasting, `false` on all other cases.
```C++
motor.isCoasting();
```


### `bool isBrakeOn()`
Returns `true` if motor brake has been engaged

Returns `false` if motor brake has been released

```C++
motor.isBrakeON();
```

**If brake has been engaged, user must release the brake first, by calling the [`brake(bool state)`](https://github.com/T81/L298/wiki/Methods#void-brakebool-state) method with literal `OFF`, in order to restore the motor functionality.**


### `unsigned char getSpeed()`
Returns the last speed that has been set by `setSpeed()` method.

```C++
motor.getSpeed();
```

In case the motor is accelerating or braking, then it returns the current speed of the motor, which is the speed of the motor at the time the method is called.


## Acceleration functionality
**Enabled by default.**

Disable by commenting out the definition in **L298.h** header file.

```C++
// comment out the following line to disable "ACCELERATION" functions
#define ACCELERATION_FUNCTIONS
```

**The `update()` method should run periodically in the `void loop()` if acceleration functions are enabled. Make sure your code is non blocking for smooth operation. It can be called multiple times in `void loop()` if needed.**


### `void update()`
Responsible for the transition of speed between current speed and desired speed, set by [`setSpeed(unsigned char speed)`](https://github.com/T81/L298/wiki/Methods#void-setspeedunsigned-char-speed) method, in the time-frame set by [`setAccelerationTime(unsigned long milliSeconds)`](https://github.com/T81/L298/wiki/Methods#void-setaccelerationtimeunsigned-long-milliseconds) method

```C++
void loop() {
// maybe other code

motor.update();

// other code
}
```


### `void setSpeed(unsigned char speed)` (extends method's [basic](https://github.com/T81/L298/wiki/Methods#void-setspeedunsigned-char-speed) functionality)

Computes the slope (dV/dt) for the transition from current speed to selected `speed`, in time (ms) set by [`setAccelerationTime(unsigned long milliSeconds)`](./Methods#void-setaccelerationtimeunsigned-long-milliseconds) method.

This slope then is used by the [`update()`](https://github.com/T81/L298/wiki/Methods#void-update) method, responsible for the speed transition. 

Calling [`setAccelerationTime(unsigned long milliSeconds)`](./Methods#void-setaccelerationtimeunsigned-long-milliseconds) with parameter `milliSeconds` set to **0**, reverts functionality back to [basic](https://github.com/T81/L298/wiki/Methods#void-setspeedunsigned-char-speed).


### `void setAccelerationTime(unsigned long milliSeconds)`
Sets the transition time between the current speed and the desired speed, set by calling `setSpeed()` method, in milliseconds.

```C++
motor.setAccelerationTime(5000);
```


### bool isAccelerating()
Returns `true` if motor is accelerating

`motor.isAccelerating();`


### bool `isBraking()`
Returns `true` if motor is decelerating

`motor.isBraking();`


## Limits functionality
Enabled by default.

Disable by commenting out the definition in **L298.h** header file.

```C++
// comment out the following line to disable "LIMITS" functions
#define LIMITS_FUNCTIONS
```

Limits functions are particularly useful in linear motion systems in order to check for and avoid collisions.

**Note: `update()` method should run periodically in the `void loop()` if limits functions are enabled. Make sure your code is non blocking for smooth operation. It can be called multiple times in a loop if needed (rare).**


### `void setLimitPins(unsigned char limitCWpin, unsigned char limitCCWpin)`
`limitCWpin` corresponds to Arduino pin used for the absolute `CW`, `BACKWARDS`, `DOWN` or `LEFT` limit
`limitCCWpin` corresponds to Arduino pin used for the absolute `CCW`, `FORWARD`, `UP` or `RIGHT` limit


### `void limitsConfiguration`(unsigned char pullup)
Configures the pins selected by `setLimitPins(unsigned char limitCWpin, unsigned char limitCCWpin)` method.

`pullup` parameter can be either literal `NO_PULLUP`, `EXTERNAL_PULLUP` or `INTERNAL_PULLUP`

Once this method is called, the pins and its configuration can not be changed.

- `NO_PULLUP`: No pullup resistors are used. Reading `HIGH` on digital pins `limitCWpin`, `limitCCWpin` means collision is detected.
- `EXTERNAL_PULLUP`: External pullup resistors are in use. A collision condition is detected if reading `LOW` on digital pins `limitCWpin`, `limitCCWpin`.
- `INTERNAL_PULLUP`: Sets up Arduino's internal pullup resistors. A collision condition is detected if reading `LOW` on digital pins `limitCWpin`, `limitCCWpin`.


### `bool checkCollision(bool limit)`
`limit` parameter accepts the direction literals `CW`, `CCW`, `FORWARD`, `BACKWARDS`, `UP`, `DOWN`, `LEFT`, `RIGHT`
Returns `true` if a collision is detected


## Current functionality
**Note: `update()` method should run periodically in the `void loop()` if current functions are enabled. Make sure your code is non blocking for smooth operation. It can be called multiple times in a loop if needed (rare).**

### `void configCurrentSense(unsigned char currentPin, double supplyVoltageMax, double senseResistor)`
- `currentPin` is the Arduino AI pin for current sense
- `supplyVoltage` the Vs value of the L298 IC power supply in Volts
- `senseResistor` the value of the current sense resistor in Ohms

```C++
motor.configCurrentSense(A3, 24, 0.001);
```


### `void setCurrent(double amperes)`
Set the maximum current in amperes.

```C++
motor.setCurrent(1.25);
```

### `double getCurrent()`
returns the current ampere measurement


```C++
motor.getCurrent();
```


### `bool checkOvercurrent()`
`true` if current is more or equal to the current value set by [`setCurrent(double current)`](https://github.com/T81/L298/wiki/Methods#void-setcurrentdouble-amperes) method

`false` otherwise or if [`setCurrent(double current)`](https://github.com/T81/L298/wiki/Methods#void-setcurrentdouble-amperes) set to zero (0)

`motor.checkOvercurrent();`


### `double maxCurrent()`
returns the maximum recording of current in amperes

`motor.maxCurrent();`


### `void resetCurrent()`
resets the maximum recording of current

`motor.resetCurrent()`;