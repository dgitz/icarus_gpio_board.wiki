# GPIO Board 
The GPIO Board is used on the ICARUS Rover.  For more info on the Rover visit: [ICARUS Rover Wiki](https://github.com/dgitz/icarus_rover_v2/wiki)

# Status
The GPIO Board is currently being designed and validated and software developed for in parallel.  Currently I have a bread-board version of the Board with all the functional components except for the force sensor circuitry.  Here's a pic:


# Design
The preliminary design for the GPIO Board will feature the following:
* Based on the Parallax Propellor
* 16 Digital Input/Outut (including Quadrature Encoder, PWM, etc)
* 4 Analog Voltage Inputs
* 4 Force sensor Inputs
* Communicates to Control Board via Serial

# LED's
  * Status LED:  
    1. While booting stays on.
    1. Blinks at 10 Hz while operating.
  * Error LED:
    1. When powered on blinks according to current FW version installed. (Major Release, Minor Release, Build #)
    1. For rest of boot cycle stays on.
    1. During normal operation turns off.
    1. If an error condition occurs stays on.

# Tasks To Complete
1. Re-number Serial messages to be in order.
1. Redefine Pin structure (Use Arrays instead of individual elements)
 
# Command List
* FirmwareVersion (M<-S)
* Diagnostic (M<-S)
* TestMessageCounter (M<-S)
* TestMessageCommand (M->S)
* Configure_DIO_PortA (M->S)
* GPIO_Board_Mode (M->S)
* Set_DIO_PortA (M->S)
* Get_DIO_PortA (M<-S)
* Configure_DIO_PortB (M->S)
* Set_DIO_PortB (M->S)
* Get_DIO_PortB (M<-S)
* Get_ANA_PortA (M<-S)
* Get_ANA_PortB (M<-S)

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