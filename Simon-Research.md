# Microcontroller

## Processors: AVR VS PIC

Both PIC and AVR chips have a vast community of support and applications for any level of programmer. AVR has become more widespread with the rise of Arduinos but that has not necessarily increased the support for independent AVR setups outside of the Arduino environment, essentially leaving the MCU community split equally between PIC, AVR, and Arduino. Additionally the wide range of chips sold by AVR and PIC provide options for anything the team might need. Both AVR and PIC can be programed in C and C++ compilers have been made for all 32 bit chips. Unfortunately programing AVR would require purchasing an AVR programmer. The PIC however can be programed with the PICkits in the lab, which several team members have been certified to use.

## PICking a processor
 
The block diagram provides an idea of what kinds of inputs will be required by the project.


Serial	5 for Spi or 2 for I2C	5
PWM	At least 2, more would be useful for running signal lines in multiple directions	5
Analog		2
Interrupt		2
Memory	Must be sufficient to hold a dozen 64 bit images and 40 secs of 16kb/s audio (just in case)	1-2Mb non-volatile 
Speed	The MIRP protocol uses a 56KHz signal sampled at twice is 112KHz. A program should run 5 times as fast as its fastest process	500KHz min
Using Microchips MAPS program yields the following
PIC32MZ 1024 EFE 064	1Mb memory, 64 pin chip, 200MHz	$8.44
PIC32MZ 2048 EFG 064	2Mb memory, same as 1024 except for more memory
Both are QFN or TQFP (square chips) more difficult to prototype	$10.56
PIC32MZ http://ww1.microchip.com/downloads/en/DeviceDoc/60001320B.pdf Page 4 for both

PIC32MX 170 F 256 B	256Kb memory, 64 Kb programmable, 21 io pins, 50Mhz	$4.49
PIC32MX page 4 http://ww1.microchip.com/downloads/en/DeviceDoc/60001168H.pdf 

PIC32MX 270 F 256 B	256Kb memory, 64 Kb programmable, 19 io pins, dedicated USB, 50Mhz	$4.84
PIC32MX page 5
The 1 and 2 MB boards are only available in TQFP64 which would require a board milled professionally, and would require a temporary board for prototyping, adding an extra $5 to the budget during prototyping and an increased turnaround time during integration.
For the 256Kb boards the difference is the number of IO pins, both are a SPDIP28 but the 270 trades some IO pins for dedicated USB pins.
Looking at the stats the PIC32MX270 is the best option; it can store and play 8bit sounds if that becomes necessary, prototyping is easier, and finally it has 19 IO pins. The PIC32MX170 is very similar and a good 2nd alternative, it has more IO pins but the 270 has seen some wide use as a very cheap USB device controller thus generating a lot of community support.
 
The PIC32MX family has a couple of minimum connections that must be made to work and program with any kind of stability
Note: The 250 is the same as the 270 but it has half the memory
 
In practice when doing fast bread boarding the only real requirement other than connecting the programmer is that there be a resistor between MCLR and power. Even that can be avoided by powering completely from the programmer. Adding capacitors will filter out rail voltage ripple, which can cause problems.

Best Microcontroller projects, “Details of PIC ICSP and how to use it for pic microcontrollers”, 2015, http://www.best-microcontroller-projects.com/pic-icsp.html, accessed 9/29/2015
 PC USB Projects, “PICkit 3 header for PIC32MXxxxFxxxB programing”, 28/8/2014 https://sites.google.com/site/pcusbprojects/5-custom-projects/r-pickit-3-header-for-pic32mx250f128b-programming accessed 9/30/2015
 
Functionally the program flows in the following manner
 
In practice everything below the red line will not be part of the program loop, instead being handled as functions in the interrupt service routine. 
 
Timer Overflow happens every 100mS. Outside of the interrupt the rest of the program is mode selection and setting the countdown timer (TimeVar=100).
 
## Timers
### How interrupts work
	On a PIC all interrupts move the Program Counter (PC) onto the stack, and shift the PC to the Interrupt Service Routine (ISR). Unlike some processors that have a couple of interrupts, on a pic all interrupts are handled by the same ISR. As all EEs learn in Computer based systems, this is a polled interrupt. Essentially an interrupt occurs and then the program looks through some status variables in order of priority and then handles those service routines. This makes programing a little more difficult but provides the ability to handle multiple simultaneous interrupts, something that is hard to do with separate ISR because typically interrupt protocol is turned off during an ISR.
Internal
	Every PIC has an internal timing register that sends an interrupt on overflow. By default every 4 tics of the active oscillator the Timer register increments. That value can be multiplied by a pre-scaler that will increase the number of ticks before the timer increments. Finally that value is multiplied by the resolution of the timer register minus the value that was preloaded into the register. This leaves us with the equation
 (stack exchange)
	Since the project uses multiple timers and requires delaying the timer when a stun is received, the easiest method is to create a single 100ms timer (the stun delay) instead of making three timers or constantly modifying the timer. Then add a variable that is decremented every time the interrupt comes up or incremented when stunned.

###External 555 timer

	Should internal timers prove unfeasible then the only remaining option would be to utilize an external timing circuit. The most obvious solution is a 555 timer in a mono-stable state.
 
Using C=900uF and R= 100 ohm in the equation 1.1*R*C=T Provides a circuit of 99mS which would be sufficiently accurate. When in mono-stable mode the circuit is awaiting an input to trigger the timer, so the same basic code can be used to handle the 100mS timer except that along with adjusting the timer variable the trigger signal must be sent to the timer.
  When triggered output is high for T=1.1*R*C
Microchip, “Section 8. Interrupts”, DS31008A datasheet, 1997, Retrieved from http://ww1.microchip.com/downloads/en/DeviceDoc/31008a.pdf (Accessed: 26 September 2015)
J.B. Calvert, “Pic Interupts”, 23 September 2010, http://mysite.du.edu/~etuttle/electron/elect77.htm (Accessed: 27 September 2015)
Microchip, “Timers: Timer0 Tutorial (Part 1)”, DS51682A datasheet, 2007, Retrieved from http://ww1.microchip.com/downloads/en/DeviceDoc/51682A.pdf (Accessed: 21 September 2015)
Elia, R., July 27 2013, PIC microcontroller tutorial #4 - Timers [Video File], Retrieved from https://www.youtube.com/watch?v=EmN7CkN72EY (Accessed: 21 September 2015)
http://www.best-microcontroller-projects.com/pic-timer-1.html some useful information on the timer1 register which is slightly different to the timer0 register
Pictures taken from
http://www.555-timer-circuits.com/operating-modes.html
http://electronics.stackexchange.com/questions/84164/pic-how-to-set-timer0-to-give-an-interrupt-at-every-1-sec





 
## Serial Communication
### SPI 
	SPI consists of 4 pin types, Serial clock (SClock), Master output Slave input (MoSi), Master input Slave output (MiSo), and slave select (ss). It can be used to control communicate between more than 2 devices if there is a separate SS pin for each slave device. It has the advantage of speed, being able to quickly select the exact device you want and requiring no overhead control to prevent both devices from using the same wire.
### I2C
	I2C can be used to communicate with any number of devices using only a Serial data line (SDA), and Serial Clock line (SCL). Because its bidirectional there is data overhead that slows the transmission down but it can simplify hardware for communicating with a several devices.
The main advantage of I2C is its ability to control a large number of devices with 2 wires, which has made it a very popular method of making cheap LED matrices. Basically a small i2c device is put in charge of a couple of LEDs, these are then daisy-chained into a larger array without significantly increasing the programming overhead. Comparatively an SPI led matrix would require either an unreasonable number of wires or a specialized overall controller and a smaller controller for every couple LEDs. Because it’s more expensive to put together the SPI arrays also tend to be bigger arrays, meaning among half inch arrays the only control option is I2C.

http://www.best-microcontroller-projects.com/i2c-tutorial.html
SPI pic data sheet http://ww1.microchip.com/downloads/en/DeviceDoc/61106G.pdf

 	
