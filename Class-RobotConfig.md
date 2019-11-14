# Class RobotConfig

This started as a clone of the PushRobot example. Its purpose is to gather all hardware and configuration related objects and methods in here, to reduce confusion that may result from having each OpMode doing its own configuration.

Usage - in an OpMode's class declaration:

```Java
RobotConfig robot;
```

In its ```init()``` function:
```Java
robot = RobotConfig(this);
```

## Public Methods

```Java
public boolean detect_touch ();
```
Return the state of the touch sensor: True if the touch sensor is in touched state.

```Java
public boolean done_turning ();
```
Return true if motor is done turning. When that is true, reset motor mode.

This method may be used to test if motors are done rotating after they are set to run a specified number of clicks.

```Java
public void drive(double lf, double rf, double lr, double rr);
```
Call to drive by specified force. Each parameter is the amount of power to apply to to each motor.

```Java
public void drive (double robotAngle, double speed);
```
Drive the robot in a specific direction, as specified by ```robotAngle``` in radians, at the given ```speed```.

```Java
public void drive_forward();
public void drive_reverse();
```
Two shorthand functions for driving forward and backward (reverse).

```Java
public void drive_over (double distance);
```
Drive forward over a specified distance.

```Java
public void drive_to (int morotPosition[]);
```
Drive the robot using RUN_TO_POSITION mode, with given motor position. The ```motorPosition``` parameter is an array of four integers, each specifying the motor encoder position for LF, RF, LR, RR motors.

```Java
public void drive_using_encoder ();
```
Set all motors in RUN_USING_ENCODER mode.

```Java
public boolean is_motor_busy ();
```
Test if any of the drive motors is busy.

```Java
```

```Java
public static RobotConfig init(OpMode opmode);
```

```Java
public void manual_drive ();
```
Untested: Manual drive using gamepad1left and right sticks.

```Java
public void puller_down();
public void puller_up();
```
Need change to match new hardware implementation: Functions to take the foundation puller down / up.

```Java
public void start ();
public void stop ();
```
Functions to start (an OpMode) and stop the robot.

```Java
public void turn (double angle);
```
Function to start turning the robot to specified angle.