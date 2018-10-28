# NOT USED - ARCHIVED

# GPIO Board 
The GPIO Board is used on the ICARUS Rover.  For more info on the Rover visit: [ICARUS Rover Wiki](https://github.com/dgitz/icarus_rover_v2/wiki)  For info on the associated software running on the ControlModule see [GPIO_Node](https://github.com/dgitz/icarus_rover_v2/wiki/ICARUS_ROVER_V2_TASK_GPIONODE)

# Status
The GPIO Board is currently being designed and validated and software developed for in parallel.  Currently I have a bread-board version of the Board with all the functional components except for the force sensor circuitry.  Here's some pics:

<img src="https://dl.dropboxusercontent.com/u/23040168/icarus_rover_v2/GPIO_Board/BBPrototype_A.jpg" alt="" width="300">
<img src="https://dl.dropboxusercontent.com/u/23040168/icarus_rover_v2/GPIO_Board/BBPrototype_B.jpg" alt="" width="300">

# Design
The preliminary design for the GPIO Board will feature the following:
* Based on the Parallax Propellor
* 16 Digital Input/Outut (including Quadrature Encoder, PWM, etc)
* 8 Analog Voltage Inputs/ 8 Force Sensor Inputs
* Communicates to Control Board via Serial

# LED's
  * Status LED:  
    1. While booting stays on.
    1. Blinks at 10 Hz while operating.
  * Error LED:
    1. When powered on blinks according to current FW version installed. (Fade Up, Major Release, Minor Release, Build #, Fade Down)
    1. For rest of boot cycle stays on.
    1. Until communication with GPIO Node starts, blinks at 10 Hz.
    1. During normal operation turns off.
    1. If an error condition occurs stays on.


# Supported Command List  (See [eROS](https://github.com/dgitz/eROS/wiki) for Message Definition)
The following commands are currently supported in the GPIO Board software.  Here, M stands for Master, and S stands for Slave.  The Master is the ControlModule, and the Slave is the GPIO Board.
* Diagnostic (0xAB12) (M<-S)
* Configure_DIO_PortA (0xAB16) (M->S)
* GPIO_Board_Mode (0xAB17) (M<->S)
* Set_DIO_PortA (0xAB18) (M->S)
* Configure_DIO_PortB (0xAB16) (M->S)
* Set_DIO_PortB (0xAB22) (M->S)
* Get_ANA_PortA (0xAB19) (M<-S)
* Get_ANA_PortB (0xAB20) (M<-S)

# In Development Command List (See [eROS](https://github.com/dgitz/eROS/wiki) for Message Definition)
The following commands are currently in development in the GPIO Board software.  Here, M stands for Master, and S stands for Slave.  The Master is the ControlModule, and the Slave is the GPIO Board.
* FirmwareVersion (0xAB25) (M<-S)
* TestMessageCounter (0xAB14) (M<-S)
* TestMessageCommand (0xAB15) (M->S)
* Get_DIO_PortA (0xAB23) (M<-S)
* Get_DIO_PortB (0xAB24) (M<-S)


# I/O List 
* DigitalInput 
* DigitalOutput
* AnalogInput
* AnalogOutput
* ForceSensorInput (Not Supported)
* UltrasonicInput (Not Supported)
* QuadratureEncoderInput (Not Supported)
* PWMOutput

# References
http://docs.kicad-pcb.org/stable/en/pcbnew.pdf

http://www.robotshop.com/en/16-channel-servo-controller-hat-kit-raspberry-pi.html

http://www.robotshop.com/en/raspberry-pi-gpio-shield.html

https://www.sparkfun.com/products/11772

https://www.adafruit.com/products/2327

https://www.sparkfun.com/products/11773

https://www.adafruit.com/products/2711