Contents
========
- **[General](./Methods#general)**
  - [`void L298()`](./Methods#void-l298)
  - [`void begin(unsigned char enable, unsigned char inputA, unsigned char inputB)`](./Methods#void-beginunsigned-char-enable-unsigned-char-inputa-unsigned-char-inputb)
- **[Basic](./Methods#basic)**
  - [`void brake(bool state)`](./Methods#void-brakebool-state)
  - [`void brakePressure(unsigned char)`](./Methods#void-brakepressureunsigned-char-pressure)
  - [`bool isBrakeOn()`](./Methods#bool-isbrakeon)
  - [`void coast()`](./Methods#void-coast)
  - [`bool isCoasting()`](./Methods#bool-isrunning)
  - [`void setDirection(bool direction)`](./Methods#void-setdirectionbool-direction)
  - [`void safeDirectionChange(bool directionRestriction)`](./Methods#void-safedirectionchangebool-directionrestriction)
  - [`bool getDirection()`](./Methods#bool-getdirection)
  - [`void setSpeed(unsigned char speed)`](./Methods#void-setspeedunsigned-char-speed)
  - [`unsigned char getSpeed()`](./Methods#unsigned-char-getspeed)
  - [`bool isRunning()`](./Methods#bool-isrunning)
- **[Acceleration](./Methods#acceleration)**
  - [`void update()`](./Methods#void-update)
  - [`void setAccelerationTime(unsigned long milliSeconds)`](./Methods#void-setaccelerationtimeunsigned-long-milliseconds)
  - [`void setSpeed(unsigned char speed)`](./Methods#void-setspeedunsigned-char-speed-1)
  - [`bool isAccelerating()`](./Methods#bool-isaccelerating)
  - [`bool isDecelerating()`](./Methods#bool-isdecelerating)
  - ~~[`bool isBraking()`](./Methods#bool-isbraking)~~
- **[Current](./Methods#current)**
  - [`void update()`](./Methods#void-update-1)
  - [`void configCurrentSense(unsigned char currentPin, double supplyVoltageMax, double senseResistor)`](./Methods#void-configcurrentsenseunsigned-char-currentpin-double-supplyvoltagemax-double-senseresistor)
  - [`void setCurrent(double amperes)`](./Methods#void-setcurrentdouble-amperes)
  - [`double getCurrent()`](./Methods#double-getcurrent)
  - [`bool checkOvercurrent()`](./Methods#bool-checkovercurrent)
  - [`double maxcurrent()`](./Methods#double-maxcurrent)
  - [`void resetCurrent()`](./Methods#void-resetcurrent)
- **[Position](./Methods#position)**
  - **[Analog](./wiki/Methods#analog)**
    - [`void update()`](./Methods#void-update-2)
    - [`void positionPin(unsigned char pin)`](./Methods#void-positionpinunsigned-char-pin)
    - [`int getPosition()`](./Methods#int-getposition)
    - [Limits](./Methods#limits)
      - [`void setPositionLimits(int lowerLimit, int upperLimit)`](./Methods#void-setpositionlimitsint-lowerlimit-int-upperlimit)
      - [`bool checkPositionLimit(bool direction)`](./Methods#bool-checkpositionlimitbool-direction)
      - [`void analogLimits(bool enable)`](./Methods#void-analoglimitsbool-enable)
  - **[Digital](./Methods#digital)**
    - [Limits](./Methods#limits-1)
      - [`void update`()](./Methods#void-update-3)
      - [`void setLimitPins(unsigned char limitCWpin, unsigned char limitCCWpin)`](./Methods#void-setlimitpinsunsigned-char-limitcwpin-unsigned-char-limitccwpin)
      - [`void configLimitPins(unsigned char pullup)`](./Methods#void-limitsconfigurationunsigned-char-pullup)
      - [`bool checkCollision(bool direction)`](./Methods#bool-checkcollisionbool-direction)


**General**
===========
### void L298()
Instantiates an L298 object

```C++
L298() motor;
```

Even though the L298 IC supports two motors, the library does not has this constrain.


```C++
// two L298 ICs with three motors
L298() motorX;
L298() motorY;
L298() motorZ;
```

or

```C++
// declaring an array of instances

const int numberOfMotors = 3;

L298 motor[numberOfMotors] = {
    L298(),
    L298(),
    L298()
};

```


### void begin(unsigned char enable, unsigned char inputA, unsigned char inputB)
Run once in `Setup()` loop.

Select which Arduino pins are connected to L298 IC's `Enable`, `Input 1` and `Input 2` pins, respectively.

`Enable` pin should be a **PWM** capable pin.

Configures the pins, sets direction to `CW` and [coasts](./Methods#void-coast) the motor.

```C++
void setup() {
    motor.begin(2, 3, 4);
}
```

or if an array of instances has been previously declared

```C++
void setup() {
    for (int thisMotor = 0; thisMotor < numberOfMotors; thisMotor++) {
       motor[thisMotor].begin();
    }
}
```


**Basic**
=========

### void brake(bool state)

Brake is described in the datasheet [[pdf](http://www.st.com/resource/en/datasheet/l298.pdf)] as **Fast Motor Stop**

If state is `ON` the motor brakes and the `MOTOR_BRAKE` status flag, returned by [`isBrakeOn()`](./Methods#bool-isbrakeon) method, is **set**.

Every other command is **discarded** unless the user explicitly calls the function with the `OFF` literal.

When called with the `OFF` literal, the motor gets in **coast** mode, the `MOTOR_BRAKE` status flag is **cleared** and the motor functionality is restored.

```C++
motor.brake(ON);  // engages motor brake
motor.brake(OFF); // releases motor brake
```



### void brakePressure(unsigned char pressure)

`pressure` parameter is the Duty Cycle applied to **Enable** pin when [`brake(ON)`](./Methods#void-brakebool-state) is called

```C++
void loop() {
    motor.brakePressure(127); // motor brake pressure set to 50%
}
```


### bool isBrakeOn()
Returns `true` if motor brake has been engaged

Returns `false` if motor brake has been released

**If brake has been engaged, user must release the brake first, by calling the [`brake(bool state)`](./Methods#void-brakebool-state) method with literal `OFF`, in order to restore the motor functionality.**

```C++
void loop() {
    motor.isBrakeON();
}
```


### void coast()

It allows the motor to coast and **sets** the `COAST` status flag, returned by [`isCoasting()`](./Methods#bool-iscoasting) method.

Coast is described in the datasheet [[pdf](http://www.st.com/resource/en/datasheet/l298.pdf)] as **Free Running Motor Stop**

Motor **brake** should be **OFF** in order to **coast**.

```C++
void loop() {
    motor.coast();
}
```


### bool isCoasting()
Returns `true` if motor is coasting

`false` on all other cases

```C++
void loop() {
    motor.isCoasting();
}
```

### void setDirection(bool direction)
Set the motor direction.

Motor speed should be 0 in order to change direction.

Bypass by calling [`safeDirectionChange(OFF)`](./#Methods/void-safeDirectionChangebool-directionRestriction)

`direction` parameter accepts the following literals:
- `CW`
- `CCW`
- `FORWARD`
- `BACKWARDS`
- `UP`
- `DOWN`
- `LEFT`
- `RIGHT`

Clears the `DIRECTION`status flag, returned by [`getDirection()`](./Methods#bool-getdirection), method in case of `CW`, `BACKWARDS`, `DOWN` or `LEFT`

Sets the `DIRECTION` status flag, returned by [`getDirection()`](./Methods#bool-getdirection), in case of `CCW`, `FORWARD`, `UP` or `RIGHT`

```C++
void loop() {
    motorX.setDirection(FORWARD);
    motorY.setDirection(DOWN);
    motorZ.setDirection(RIGHT);
}
```


### void safeDirectionChange(bool directionRestriction)
`directionRestriction` accepts `ON`, `OFF` literals.

`ON`: Default. Change motor direction only if motor speed is zero, by calling [`setSpeed(0)`](./Methods#void-setspeedunsigned-char-speed) first.
`OFF`: Bypass the default restriction of changing direction, without having to zero the motor speed.

```C++
void loop() {
    motor.safeDirectionChange(OFF);
}
```


### bool getDirection()
Returns `true` if direction is set either to `CCW`, `FORWARD`, `UP` or `RIGHT`

Returns `false` if direction is set either to `CW`, `BACKWARDS`, `DOWN` or `LEFT`

```C++
void loop() {
    motor.getDirection();
}
```


### void setSpeed(unsigned char speed)
`speed` parameter sets the speed of of the motor by changing the duty cycle of `enable` pin.

It accepts values between **0 - 255**, mapped to **0% - 100%** speed, respectively.

Clears the `RUNNING` status flag, return by [isRunning()](isRunn) method, if `speed` = 0

Sets the `RUNNING` status flag, return by [isRunning()](isRunn) method, if `speed` > 0

Functionality of `setSpeed` method is expanded
- if [acceleration functions](./Methods#acceleration-functionality) are enabled
- if [position functions](./Methods#position) are enabled

```C++
void loop() {
    motor.setSpeed(127); // set motor speed to 50%
}
```


### unsigned char getSpeed()
Returns the last speed that has been set by `setSpeed()` method.

In case the motor is accelerating or decelerating, then it returns the current speed of the motor, which is the speed of the motor at the time the method is called.

```C++
void loop() {
    motor.getSpeed();
}
```



### bool isRunning()
`true` if motor is running

`false` otherwise.

```C++
void loop() {
    motor.isRunning();
}
```


**Acceleration**
================
**Enabled by default.**

Disable by commenting out the `ACCELERATION_FUNCTIONS` definition in **L298.h** header file.

```C++
// comment out the following line to disable "ACCELERATION" functions
#define ACCELERATION_FUNCTIONS
```


### void update()

**The [`update()`](./Methods#void-update) method should run periodically in the `void loop()` when acceleration functions are enabled. Make sure your code is non blocking for smooth operation. It can be called multiple times in `void loop()` if needed.**

This method is responsible for the transition of speed between current speed and desired speed, set by [`setSpeed(unsigned char speed)`](./Methods#void-setspeedunsigned-char-speed) method, in the time-frame set by [`setAccelerationTime(unsigned long milliSeconds)`](./Methods#void-setaccelerationtimeunsigned-long-milliseconds) method

The `update()` method extends in case the [CURRENT](./Methods#void-update-1), [ANALOG](./Methods#void-update-2) or [DIGITAL](./Methods#void-update-3) functions are enabled

```C++
void loop() {
    // some code
    motor.update(); // run in main loop
    // other code
}
```

### void setAccelerationTime(unsigned long milliSeconds)
Sets the transition time between the current speed and the desired speed, set by calling [`setSpeed()`](./Methods#void-setspeedunsigned-char-speed-1) method, in milliseconds.

```C++
void loop() {
    motor.setAccelerationTime(5000);
}
```


### void setSpeed(unsigned char speed)
###### (extends method's [basic](./Methods#void-setspeedunsigned-char-speed) functionality)

Computes the slope (dV/dt) for the transition from current speed to selected speed, in time (ms) set by [`setAccelerationTime(unsigned long milliSeconds)`](./Methods#void-setaccelerationtimeunsigned-long-milliseconds) method.

The slope then is used by the [`update()`](./Methods#void-update) method, responsible for the speed transition. 

Calling [`setAccelerationTime(0)`](./Methods#void-setaccelerationtimeunsigned-long-milliseconds), reverts functionality back to [basic](./Methods#void-setspeedunsigned-char-speed).

```C++
void loop() {
    motor.SetAccelerationTime(5000); // set transition time from current speed to set speed @ 5s
    motor.speed(127) // set speed to reach 50% of max speed
    motor.update();  // update must run in main loop
}
```


### bool isAccelerating()
`true` if motor is accelerating

`false` otherwise

```C++
void loop() {
    motor.isAccelerating();
}
```


### bool isDecelerating()
`true` if motor is decelerating

`false` otherwise

```C++
void loop() {
    motor.isDecelerating();
}
```


### ~~bool isBraking()~~
~~Returns `true` if motor is braking~~

```C++
void loop() {
    motor.isBraking();
}
```


**Current**
===========
**Enabled by default.**

### void configCurrentSense(unsigned char sensePin, double supplyVoltageMax, double senseResistor)
- `sensePin` is the Arduino AI pin for current sense
- `supplyVoltage` the Vs value of the L298 IC power supply in Volts
- `senseResistor` the value of the current sense resistor in Ohms

```C++
void setup() {
    motor.configCurrentSense(A3, 24, 0.001); // can not run in run-time
}
```


### void setCurrent(double amperes)
Set the maximum current in amperes.
Default 2.0 amperes.

```C++
void loop() {
    motor.setCurrent(1.25);
}
```


### double getCurrent()
returns the current ampere measurement

```C++
void loop() {
    motor.getCurrent();
}
```


### bool checkOvercurrent()
`true` if current is equal or greater than the current value set by [`setCurrent(double current)`](./Methods#void-setcurrentdouble-amperes) method

`false` otherwise

```C++
void loop() {
    motor.checkOvercurrent();
}
```


### double maxCurrent()
returns the maximum recording of current in amperes

```C++
void loop() {
    motor.maxCurrent();
}
```


### void resetCurrent()
resets the maximum recording of current

```C++
void loop() {
    motor.resetCurrent();
}
```


### void update()
Updates the current measurement variable, returned by [`getCurrent()`](./Methods#double-getcurrent) method

Updates the OVERCURRENT status flag returned by [`bool checkOvercurrent()`](./Methods#bool-checkovercurrent)

Updates the maximum current variable returned by [`double maxCurrent()`](./Methods#double-maxcurrent)

**Note: [`update()`](./Methods#void-update-1) method should run periodically in the `void loop()` if CURRENT functions are enabled. Make sure your code is non blocking for smooth operation. It can be called multiple times in a loop if needed.**

```C++
void loop() {
    motor.update(); // update should run in the main loop
}
```

**Position**
===========

## Analog

**Enabled by default.**

Disable by commenting out the definition in L298.h header file.

```C++
// comment out the following line to disable ANALOG functions
#define ANALOG_FUNCTIONS
```

### void positionPin(unsigned char pin)
`pin` the Arduino AI pin used for position sensor reading (e.g potentiometer)

```C++
void setup() {
    motor.positionPin(A0); // CHECK ME AGAIN if running in runtime
}
```


### int getPosition()
Return the current position of the motor in terms of bits (0 - 1023)

```C++
void loop() {
    motor.getPosition();
}
```

## Limits

### void setPositionLimits(int lowerLimit, int upperLimit)
Sets the boundaries of motor motion.

Can change in run-time.
 
`lowerLimit` the lower limit of position sensor reading at which or below the motor is stopped. Range: 0 - 1023

`upperLimit` the upper limit of position sensor reading at which or above the motor is stopped. Range: 0 - 1023

`lowerLimit` must always be less than `upperLimit`

**Enables the analog limits. CHECK ME AGAAIIIIINNNNN**

Defaults to `0 - 1023` range when [`begin()`](./Methods#void-beginunsigned-char-enable-unsigned-char-inputa-unsigned-char-inputb) method is called.

```C++
motor.setPositionLimits(400, 850);
```


### bool checkPositionLimit(bool direction)
`direction` parameter accepts the direction literals `CW`, `CCW`, `FORWARD`, `BACKWARDS`, `UP`, `DOWN`, `LEFT` and `RIGHT`

`true` if position value for `direction` is greater of equal to the corresponding value set by [`void setPositionLimits`](./Methods#void-setpositionlimitsint-lowerlimit-int-upperlimit)

`false` otherwise

```C++
void loop() {
    motor.checkPositionLimit(UP);
}
```

### void analogLimits(bool enable)
Enable or disable the analog limits.

`enable` parameter can be `ON` or `OFF`.

```C++
void loop() {
    motor.analogLimits(OFF); // disable the analog limits restrictions
}
```

## Digital
Disable by commenting out the `DIGITAL_FUNCTIONS` definition in L298.h header file.

```C++
// comment out the following line to disable DIGITAL functions
#define DIGITAL_FUNCTIONS
``` 


## Limits

### void update() CHECK ME AGAIN
Updates the position variable returned by [`getPosition()`](./Methods#int-getposition) method

Restricts motion according the ANALOG limits set by [`void setPositionLimits(int lowerLimit, int upperLimit)`](./Methods#void-setpositionlimitsint-lowerlimit-int-upperlimit) method

**Note: `update()` method should run periodically in the `void loop()` if current functions are enabled. Make sure your code is non blocking for smooth operation. It can be called multiple times in a loop if needed.**

```C++
void loop() {
    motor.update(); // update should run in the main loop
}
```


### void setLimitPins(unsigned char limitCWpin, unsigned char limitCCWpin)
`limitCWpin` corresponds to Arduino pin used for the absolute `CW`, `BACKWARDS`, `DOWN` or `LEFT` limit

`limitCCWpin` corresponds to Arduino pin used for the absolute `CCW`, `FORWARD`, `UP` or `RIGHT` limit

```C++
void Setup() {
    motor.setLimitPins(6, 7); // set pins 6, 7 as lower and upper digital limit pins, respectively
}
```

### void limitsConfiguration(unsigned char pullup)
Configures the pins selected by `setLimitPins(unsigned char limitCWpin, unsigned char limitCCWpin)` method.

`pullup` parameter can be either literal `NO_PULLUP`, `EXTERNAL_PULLUP` or `INTERNAL_PULLUP`

Once this method is called, the pins and its configuration can not be changed in run-time (while program is running).

- `NO_PULLUP`: No pullup resistors are used. Reading `HIGH` on digital pins `limitCWpin`, `limitCCWpin` means collision is detected.
- `EXTERNAL_PULLUP`: External pullup resistors are in use. A collision condition is detected if reading `LOW` on digital pins `limitCWpin`, `limitCCWpin`.
- `INTERNAL_PULLUP`: Sets up Arduino's internal pullup resistors. A collision condition is detected if reading `LOW` on digital pins `limitCWpin`, `limitCCWpin`.

```C++
void Setup() {
    motor.limitsConfiguration(INTERNAL_PULLUP);
}
```

### bool checkCollision(bool direction)
`direction` parameter accepts the direction literals `CW`, `CCW`, `FORWARD`, `BACKWARDS`, `UP`, `DOWN`, `LEFT`, `RIGHT`

`true` if collision in chosen is detected

`fasle` otherwise

```C++
void loop() {
    motor.checkCollision(LEFT);
}
```