# Infrared Communication

## IR Receiving 

Since IR LED can be received by the IR receiving logic directly, the simple IR logic circuit can be drawn as below.
 
Figure 1. Simply IR Receiver Logic 


IR receiver 

	TSOP 75456WTR	TSOP85356AP5TT
Foot Print Type	Surface Mount	Surface Mount
Pin amount 	4	4
Voltage range	2.5V~5V	2.5 V ~5.5 V
Range	30m	35m
Wavelength	840nm~960nm	700nm~1100nm 
Frequency	30kHz~56kHz	56kHz
High Level Pulse Width	0.8mS	15mS
Low Level Pulse Width	0.8mS	15mS

   
              TSOP85356AP5TT                  		TSOP75456WTR

IR Receiver First Choice: TSOP 75456WTR
Actually these two receivers have similar characteristic. The only different is their view angle. Considering the view angle and the price, TSOP 75456WTR is the first choice for IR receiver design. The price for each one is $1.78. 


IR Receive Secondary Choice: TSOP85356AP5TT  
The view angle for this IR receiver is 90 degree. So, for all direction it only needs two or three. The price for each one is $2.78. It is a little bit expensive than the first choice.

Useful Datasheet Resources:
TSOP85356AP5TT: http://www.mouser.com/ds/2/427/tsop85ap-107269.pdf
TSOP 75456WTR: http://uk.rs-online.com/web/p/ir-receivers/8187697/

IR Emitting
  
			           IR Emitting using MOSFET
 
          				 IR Emitting using BJT

IR LED 
	APT1608F3C	720-SFH4247Z
Max Forward Current 	20mA	70mA
Forward Voltage	1.2V	1.6V
Sensitive wavelength	940nm	940nm
View Angle	120	65
Cost	0.26	0.64

   
     	APT1608F3C				720-SFH4247Z


IR Emitter First Choice: 720-SFH4247Z

Actually, there is no directly different between these two components. Even though its beam angle is 65 degree, but because of the MOSFET max current, this is the first choice.

IR Emitter Secondary Choice: APT1608F3C	

120-beam angle is greater than the first one but the control switch is MOSFET, APT1608F3C is the secondary choice. If use BJT, this can be the first choice.

Useful Datasheets Resources:
720-SFH4247Z: http://www.mouser.com/ds/2/216/APT1608F3C-80735.pdf 
720-SFH4247Z: http://www.mouser.com/ds/2/311/SFH%204247,%20Lead%20(Pb)%20Free%20Product%20-%20RoHS%20Compliant-318925.pdf



Control Part First Choice: MOSFET ALD1103

MOSFET is voltage control, the saturation-working region is
 Vds> Vgs-Vt, so there is no need to worry about the current since the Ids max value is 70mA and VT is 0.7V. The price is 3.49

Control Part Secondary Choice: BJT 2N2222A
BJT is the current control, so it is necessary to consider the current for BJT to make sure it works in the amplifier region. The requirement for amplifier region is Vc>Vb>Ve. The price is $1. 91.

Useful Datasheets Resources:
2N2222A: http://www.mouser.com/ds/2/68/2n2221a-46073.pdf
ALD1103: http://pdf.datasheetcatalog.com/datasheet/ald/ALD1103.pdf
