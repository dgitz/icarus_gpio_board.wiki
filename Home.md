# GPIO Board 
The GPIO Board is used on the ICARUS Rover.  For more info on the Rover visit: [ICARUS Rover Wiki](https://github.com/dgitz/icarus_rover_v2/wiki)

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
    1. While booting stays on, then turns off.
    1. If an error condition occurs stays on.

# Tasks To Complete
1. Re-number Serial messages to be in order.
1. Redefine Pin structure (Use Arrays instead of individual elements)
 
# Command List
* FirmwareVersion
* Diagnostic
* TestMessageCounter (Not Supported)
* TestMessageCommand (Not Supported)
* Configure_DIO_PortA
* GPIO_Board_Mode
* Set_DIO_PortA
* Get_DIO_PortA
* Configure_DIO_PortB
* Set_DIO_PortB
* Get_DIO_PortB
* Get_ANA_PortA
* Get_ANA_PortB

# I/O List 
* DigitalInput 
* DigitalOutput
* AnalogInput
* ForceSensorInput (Not Supported)
* UltrasonicInput (Not Supported)
* QuadratureEncoderInput (Not Supported)
* PWMOutput

# References
http://www.robotshop.com/en/16-channel-servo-controller-hat-kit-raspberry-pi.html
http://www.robotshop.com/en/raspberry-pi-gpio-shield.html
https://www.sparkfun.com/products/11772
https://www.adafruit.com/products/2327
https://www.sparkfun.com/products/11773
https://www.adafruit.com/products/2711