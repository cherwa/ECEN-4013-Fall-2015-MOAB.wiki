Battery

Primary Choice
 
This Lithium battery (MLP674361) has a slim form factor yet still has 2000mAh at 3.7V nominal. At a reasonable cost of $13.90, it can be reused through every iteration of the design.









Alternative Choice
 
This Lithium battery (354) has more than double the capacity of the first selection and cost $19.95. It is 4400mAh at 3.7V. It can still be used with either selected charger.













Charger

Primary Choice
  
This charger (259) will be mounted on the MOAB. It has the ability to charge the battery and supply power simultaneously. It capable of supplying a range of current based on a resistor across the programming pin. For use in the MOAB, a resistor of 1k will be soldered in place to supply a constant charging current of 1000mA to the lithium battery. There is an option to use a thermistor with the MCP73833, however in this design it is not being utilized. There is still the ability to use it if desired.  In the case of the primary battery choice, this charge current is exactly 0.5C (the recommended charge current). This charger will still work with the second choice battery. It will just take longer to charge. The price for this charger is $12.50. It can be reused over every iteration. 
Alternative Choice
  
This charger (1304) is cheaper at $5.95. It would not be mounted on the MOAB. So, this would not have the potential for damage when being thrown. The max charging rate of 500mA is achieved by soldering a bridge on the back. Even though this is not the recommended charging rate of the batteries, it will just take the batteries longer to charge. It may be un-desirable for the second choice of battery because it would only be charging at about 0.1C. 










Low Voltage Cutoff

Circuit
 
Simulation
 
 
This circuit is designed to stop the batteries from over discharging. The recommended cutoff voltage of the second battery it slightly lower than the first choice. This is negligible though. A comparator is used in order to activate a depletion mode p-channel MOSFET [4]. R1 and R2 create a voltage divider that makes the non-inverting pin 3.0V (cutoff voltage). The battery is connected to the inverting input. Once the battery voltage drops enough, the non-inverting pin voltage surpasses the inverting pin. This results in the output to become high. Once the battery becomes high the hysteresis resistor, R4, give feedback to the non-inverting pin raising its voltage [2]. This locks in the cutoff. R3 was only necessary for the simulation to measure the voltage at the op-amp output. 

Primary Choice hardware
 
This comparator (TC75S70L6X) is only $0.63. It has a low operating voltage (1.3V-5.5V) and low supply current. This is suited to the need. It will be powered with 3.3V and will only be activating a P-Channel MOSFET. The packaging is available with only one comparator so this can help minimize footprint.

 
This P-channel (BSH205G2) MOSFET is $.0.54.  It has a greater Rds resistance than the alternative choice, approximately 150mOhm, but it should still be negligible. It can handle a maximum of -2A. 


Alternative Choice Hardware
 
This comparator (TLV1701) is $1.41. It has a supply range of 2.2V to 36V. In typical applications of the data sheet it suggest “overvoltage and undervoltage detectors”. This makes it a good backup because it is designed for this purpose. However, the cheaper and smaller first choice should achieve the goal. 
  
This P-Channel MOSFET (CSD23203W) cost only $0.80. It can handle up to -3A and has less than 20mOhm Rds at -3.3V Vgs. 


























Voltage Regulator

Primary Choice 

  
This voltage regulator (TPS63001) cost $3.15. This model has a fixed output voltage of 3.3V which should support everything on the MOAB. If it is later decided another voltage is needed, this chip also comes in a variable output voltage of up to 5.5V. When the EN pin I low, the chip only consumes 20nA of current. It is accurate within +/-1%. This output current limit is 1.6A which is more than enough for the MOAB. According to the data sheet, for the variable output voltage, Vout=(R1+R2)/R2x1.204 with R1||R2=19kOhm for accuracy. For 3.3V Vout R1=52.3kOhm and R2=30.1kOhm. For the application, EN would be shorted to IN. Another possibility with this configuration would be to control the EN with an N-channel MOSFET instead of using the P-channel MOSFET to control the output out the voltage regulator. 

Alternative Choice
 
 
This voltage regulator (TPS630242) is $3.47. It has a fixed output voltage of 3.3V but it is also available in packages that are adjustable 2.5V-3.6V. It can handle a max current of 1.5A in boots mode.   This package in not as easy to use as the primary choice. The pins underneath are impossible to trouble shoot.  
Table
	Item	Price	Package	Notes
Battery				
	MLP674361*	$13.90	63.5 x 44 x7 mm	2000 mAh Lithium Polymer.
Discharge Voltage: 3.0V.
	354	$19.95	65 x 37.5 x 18 mm	4400 mAh Lithium Ion.
Discharge Voltage: 2.75V.
Charger				
	259*	$12.50	33 x  35 x 7 mm	Adjustable charge current from 100mA to 1000mA.
	1304	$5.95	30 x 12.5 x 8 mm	Charge current 100mA or 500mA.
Low Voltage Cutoff				
Op Amp	TC75S70L6X*	$0.63	MP6C-6	Operating Voltage: 1.3-5.5V.
Low supply current.
	TLV1701	$1.41	Sot-23-5	Operating Voltage: 2.2-36V.
Common application is undervoltage detectors.
P-Channel
MOSFET	CSD23203W*	$0.80	DSBGA-6	Id: -3A.
Vgs Threshold: -0.8V.
Lower resistance for operated range.
	BSH205G2	$0.54	TO-236AB	Id: -2.3A.
Vgs Threshold: 950mV
Voltage Regulator				
	TPS73733QDRBRQ1*	$2.01	VSON-8	Input Voltage: 2.2V-5.5V.
Output Voltage 3.3V.
Output Current Limit: 3A.
Output Voltage Noise: 89uV.
	TPS630242	$3.47	DSBGA-20	Input Voltage: 2.5V-5.5V.
Output Voltage 3.3V.
Output Current Limit: 1.5A.
Output Voltage Noise: 60mV.
Requires more overhead.
Higher Efficiency.
(* Primary Choice)