Charger
 
The charger has a 1000 ohm resistor soldered on to make the charging current 1000mA, an appropriate charging rate for this battery. In the final stage of charging, voltage is 4.2V which is exactly as expected.
 
Battery

  
In order to test the battery life, the voltage regulator was used to create a constant current load. The voltage regulator could not dissipate the heat needed for the constant full load current, so a 280mA (approximately 50%) load current was used, which simulates continuous operating current draw appropriately. The battery supplied 4.7Wh in this test at a current of 280mA. In order to sustain the MOAB for 2 hours, the minimum needed was 2.16Wh, so this system is well within acceptable range.
 
Voltage Regulator
 
 
 
 
 
When the board was first made, the circuit did not work. A new TPS6001 voltage regulator chip was then soldered on, and it began to perform properly. The voltage regulator is producing a consistent voltage across the battery voltage range the MOAB would be utilizing. Worst case, the output is 20mV higher than desired, but this is still within the acceptable tolerance. The regulator does have a small quirk; if the power supply was hooked up and then turned on, the regulator would fail, but when the power supply was turned on first, then hooked up, the regulator would perform as expected. To eliminate this as a problem, the regulator was tested with the battery, and it performed properly. The voltage regulator supplied a constant 280mA (50% load) without heating up. It was unable to sustain a constant full load current due to heat dissipation problems. However, this is acceptable. It is unreasonable to expect a constant full load current. 
 
Low Voltage Cutoff
 
 
 
 
 
Due to the hysteresis resistor, the voltage cutoff occurs at a lower resistance than expected when the battery is discharging. To fix this problem, the circuit was redesigned (above) with a 50k trimmer potentiometer to be implemented for iteration 1. The trimmer potentiometer can then be used to adjust the discharging cutoff voltage to 3.0V. The hysteresis action performed properly, because the power would turn back on at a higher voltage when the battery would be charging. Also, there was a problem with a via intersecting with an unintended trace. The layout was addressed to fix this.
