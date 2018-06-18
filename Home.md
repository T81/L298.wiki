Defining the direction of motor rotation
========================================

In accordance with DIN EN 60034-8, the direction of rotation of a motor is defined as follows:
* The direction of rotation is the direction viewed from the drive end.
* The drive end is the side with the shaft extension.
* For machines with two shaft extensions, the drive end is:
  * the end with the bigger shaft diameter
  * the end on the opposite side to the fan, if both shaft extensions have the same diameter.

when viewed from the drive end (viewing direction from drive end to non-drive end). Motors with counter-clockwise rotation turn the shaft in a counter-clockwise direction when viewed from the drive end (viewing direction from drive end to non-drive end)

![Clockwise rotation](https://cache.industry.siemens.com/dl/files/536/60605536/img_55322/v1/rechtslauf_76.jpg)
![Counterclockwise rotation](https://cache.industry.siemens.com/dl/files/536/60605536/img_55321/v1/linkslauf_76.jpg)
## Description
**L298** is an easy to use Arduino library for driving motors using the **L298 Dual Full-Bridge Driver**.

It can be used with any **L298N**, **L298HN** or **L298P** IC.

The main features of this library includes non blocking code, code stripping on demand and extensive Unit Tests using the [ArduinoUnit](https://github.com/mmurdoch/arduinounit) library.

This library has been creating having the user's comfort in mind...


# L298 Dual Full-Bridge Driver library for Arduino

### Yet another L298 Dual H-Bridge driver library for arduino (with advanced functionality though!)
Eventhough there are a lot of libraries/code out there dealing with this IC,
the lack of some basic or even advanced functionalities lead to the development of this one.

### Features
- [x] Non blocking code
- [x] [Unittested](https://github.com/T81/L298/new/master?readme=1#unittests)
- [x] Adjustable code
- [x] Optional Debug messages

* **Basic**
  - [x] Adjustable speed
  - [x] Coasting
  - [x] Braking
  - [ ] Motor status flags
    - [x] Running
    - [x] Direction
    - [x] Accelerating
    - [x] Braking
    - [x] Coasting
    - [x] Full stop brake on
    - [x] CW limit triggered
    - [x] CCW limit triggered
    - [x] Overcurrent
    - [ ] Configuration error

* **Advanced / Optional**
  - [x] Acceleration
  - [x] Deceleration
  - [x] Position feedback
  - [x] Limits setup
    - [x] Collision detection (digital)
    - [x] Motor position (analog)
    - [x] Max current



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
Feel free to fork this repository, mess around and make pull requests.