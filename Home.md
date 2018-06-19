# L298 Dual Full-Bridge Driver library for Arduino
**L298** is an easy to use Arduino library for driving motors using the **L298 Dual Full-Bridge Driver**.

It can be used with any **L298N**, **L298HN** or **L298P** IC.

The main features of this library includes non blocking code, code stripping on demand and extensive Unit Tests using the [ArduinoUnit](https://github.com/mmurdoch/arduinounit) library.

This library has been creating having the user's comfort in mind...


### Features
- [x] Non blocking code
- [x] [Unit-tested](https://github.com/T81/L298/new/master?readme=1#unittests)
- [x] Adjustable code
- [x] Optional Debug messages

* **Basic**
  - [x] Adjustable speed
  - [x] Coasting
  - [x] Braking
  - [ ] Motor status indicators
    - [x] Running
    - [x] Direction
    - [x] Accelerating
    - [x] Decelerating
    - [ ] Braking
    - [x] Coasting (Free Running Motor Stop)
    - [x] Brake On (Fast motor stop)
    - [x] CW limit triggered
    - [x] CCW limit triggered
    - [x] Over-current
    - [ ] Configuration error

* **Advanced / Optional**
  - [x] Acceleration
  - [x] Deceleration
  - [x] Position feedback
  - [x] Limits setup
    - [x] Collision detection (digital)
    - [x] Motor position boundaries (analog)
    - [x] Maximum current



## Getting started
Download and unzip `L298` folder in arduino's `Library` folder

## Non blocking code
All time-dependent functions are written without using the delay() function

## Unittests


### Acceleration / Deceleration

### Position feedback


### Adjustable code
> With a lot of functionlaity, comes a lot of overhead. -- **__Unknown programmer__**

Since having a ton of functionality available on your disposal sounds great,
on the contrary unecessary code adds up to limited resources.

The user has the ability to strip out not needed code by editing the `L298.h` header file.
```
// comment out the following line to disable "ACCELERATION" functions
#define ACCELERATION_FUNCTIONS

// comment out the following line to disable "CURRENT" functions
#define CURRENT_FUNCTIONS

// comment out the following line to disable "LIMITING" functions
#define LIMITING_FUNCTIONS

// comment out the following line to disable "POSITION" functions
#define POSITION_FUNCTIONS
```
### Unittests

### Contributing
Feel free to fork this repository, make changes and create pull requests.