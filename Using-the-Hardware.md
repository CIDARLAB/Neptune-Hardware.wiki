## Contents
1) [Setting up the system] (#Setting up the system)

2) [Controlling via Arduino IDE] (#Controlling via Arduino IDE)

3) [Controlling via Neptune's GUI] (#Controlling via Neptune's GUI)


#Setting up the system
This section details how to assemble the system properly. Please follow this to ensure your system works correctly and as intended.
### Mechanical Setup
+ Screw in servo to servo holder.
+ Screw in servo arm to servo parallel to the ground.
+ Screw in servo holder to MEC board.
+ Screw in piston rod to servo arm, in the hole farthest away from the center and closest to the syringe.
+ Screw in piston rod to syringe attachment.
+ Slip syringe in syringe attachment.
+ Slip syringe in syringe holder.
+ Move syringe holder back such that the syringe is completely dispensed (plunger is at 0 uL dispensed). 
+ Orient syringe holder so piston arm is straight and the syringe holder is over holes of MEC board.
+ If needed, unscrew the servo holder a bit and slide back and forth to ensure piston rod is straight.
+ Slip syringe out of syringe holder.
+ Screw in syringe holder to MEC board.
+ Slip syringe into syringe holder.
Now you are good to go!

### Firmware Setup
+ Must change lines including the following code:

  pwm0.begin();

  pwm0.setPWMFreq(analog);    // ANALOG

  pwm1.begin();

  pwm1.setPWMFreq(digital);   // DIGITAL

+ Replace 'analog' or 'digital' with the correct representation of your system. For example if you are using digital servos on shield 0 (the first shield on the Arduino) then the initialization line should read:

  pwm0.begin();

  pwm0.setPWMFreq(analog);    // ANALOG

If you are using analog servos on shield 0, the line should read:

  pwm0.begin();

  pwm0.setPWMFreq(digital);    // DIGITAL

+ NOTE: YOU CANNOT USE ANALOG AND DIGITAL SERVOS ON THE SAME SHIELD! This is impossible due to the inner-workings of the shields used. If bot digital and analog servos are desired/chosen, simply buy two servo shields.
Now you are good to go!

### Electrical Setup
+ Solder on the following components on the Arduino Mega:
  + Noting. Do not solder onto this board!
+ Solder on the following components on EACH Arduino motor control shield:
  + Barrel power connector (where the power is marked)
  + Capacitor (where capacitor spot is marked)
  + Headers (to stand on Arduino Mega or other shields)
  + Right-angle headers (to attach servos to)
+ To stack headers, you must use a drop of solder to bridge the corresponding address jumper for each binary '1' in the address to program the address offset. 
  + For more info see this link: https://learn.adafruit.com/adafruit-16-channel-pwm-slash-servo-shield/stacking-shields
+ Plug in USB connector to Arduino mega and the barrel laptop power supply to each servo shield; verify that the red and green LEDs are lit for all shields.
Now you are good to go!
  

## Using Arduino IDE
+ Set servo to its lowest PWM setting lookup on the [Technical Documentation] (Technical Documentation) page.
+ Unscrew servo arm from servo.
+ Screw back in parallel to the ground such that the arm will move clockwise when pulling back on the syringe. Ensure that the syringe is dispensed fully at this stage (plunger is at 0 uL dispensed).
+ Set servo to its highest PWM setting noted on the [Technical Documentation] (Technical Documentation) page and verify that it moved clockwise backwards.

## Using Neptune GUI
+ Send syringe to maximum, then minimum uL amount.
+ Unscrew servo arm from servo.
+ Screw back in parallel to the ground such that the arm will move clockwise when pulling back on the syringe. Ensure that the syringe is dispensed fully at this stage (plunger is at 0 uL dispensed).
+ Set syringe to pull all the way back and verify that it moved clockwise backwards.

#Controlling via Arduino IDE
The Arduino firmware expects instructions via either 8 or 12 numbers in a row. These are explained below:
Pump ID -- PWM Value -- Time to Dispense

*NOTE: Time to dispense is optional, and if absent the servo will go to specified PWM value as fast as possible.

This results in the syringe having two modes: VALVE mode (sending only 8 numbers) and DISPENSER mode (sending 12 numbers).
### Pump ID
+ 0000 will send commands to pin 0 on shield 1
+ 0005 will send commands to pin 5 on shield 1
+ 0016 will send commands to pin 0 on shield 2
+ 0021 will send commands to pin 5 on shield 2
+ 0032 will send commands to pin 0 on shield 3
+ etc...

### PWM Value
+ Each servo has a set minimum and maximum value at a specified update rate. These values can be found on the [Technical Documentation] (Technical Documentation) page.
+ 0180 will send PWM value of 180 to the servo 
+ 2000 will send PWM value of 2000 to the servo
+ etc...
+ Note that the actual analog value sent to the servo depends on the update rate through the following formula: _(PWM_value/2^12)*(1/update_rate)_

### Time to Dispense
+ Time in seconds to get from the current PWM value to desired PWM value.
+ 0030 instructs servo to take 30 seconds to go from its current PWM value and position to the desired PWM value and position
+ 0120 instructs servo to take 120 seconds to go from its current PWM value and position to the desired PWM value and position
+ etc...

### Overall examples
+ 00010300 sends Pump 1 on shield 1 a PWM value of 300 as a valve (as fast as possible)
+ 03602000060 sends Pump 4 on shield 3 to PWM value 200 in 60 seconds in even PWM increments. For example, if the servo was already at PWM value 320, it will send out 2 PWM values per second to the servo for 60 seconds until the servo receives a PWM value of 200. This is a dispenser.

#Controlling via Neptune's GUI
+ Going from the build page, select the servos and syringes you will be using.
+ Assemble system through steps detailed above.
+ On the Control page, simply click on a valve to open and close it. You can edit how much it opens and closes on the settings page.
+ To operate dispensers, select one and either (1) press on the up/down arrow keys or (2) enter a flow rate.