##Charger
 ![](https://cloud.githubusercontent.com/assets/14894725/10747596/24d83e5a-7c25-11e5-81bb-e956ae5c48a7.jpg)
The charger has a 1000 ohm resistor soldered on to make the charging current 1000mA, an appropriate charging rate for this battery. In the final stage of charging, voltage is 4.2V which is exactly as expected.
 
##Battery

![](https://cloud.githubusercontent.com/assets/14894725/10747597/24dbe244-7c25-11e5-9cdb-5ba6086e66b0.jpg)  
![](https://cloud.githubusercontent.com/assets/14894725/10747598/24dfb914-7c25-11e5-999f-b12b923d850e.PNG)
In order to test the battery life, the voltage regulator was used to create a constant current load. The voltage regulator could not dissipate the heat needed for the constant full load current, so a 280mA (approximately 50%) load current was used, which simulates continuous operating current draw appropriately. The battery supplied 4.7Wh in this test at a current of 280mA. In order to sustain the MOAB for 2 hours, the minimum needed was 2.16Wh, so this system is well within acceptable range.
 
##Voltage Regulator
 
 
 ![](https://cloud.githubusercontent.com/assets/14894725/10747600/24eb5f80-7c25-11e5-8a04-c3d43ffb38c4.png)
 ![](https://cloud.githubusercontent.com/assets/14894725/10747599/24e5ed20-7c25-11e5-9716-c88f759cdb65.jpg)
 ![](https://cloud.githubusercontent.com/assets/14894725/10747601/24edeaa2-7c25-11e5-8989-82c06a718cd7.PNG)
![](https://cloud.githubusercontent.com/assets/14894725/10747602/24f11100-7c25-11e5-8f80-e50ecf7058ba.PNG)
When the board was first made, the circuit did not work. A new TPS6001 voltage regulator chip was then soldered on, and it began to perform properly. The voltage regulator is producing a consistent voltage across the battery voltage range the MOAB would be utilizing. Worst case, the output is 20mV higher than desired, but this is still within the acceptable tolerance. The regulator does have a small quirk; if the power supply was hooked up and then turned on, the regulator would fail, but when the power supply was turned on first, then hooked up, the regulator would perform as expected. To eliminate this as a problem, the regulator was tested with the battery, and it performed properly. The voltage regulator supplied a constant 280mA (50% load) without heating up. It was unable to sustain a constant full load current due to heat dissipation problems. However, this is acceptable. It is unreasonable to expect a constant full load current. 
 
##Low Voltage Cutoff
 
 ![](https://cloud.githubusercontent.com/assets/14894725/10747603/24f61ad8-7c25-11e5-9f49-34d12ef6fb74.png)
 ![](https://cloud.githubusercontent.com/assets/14894725/10747592/24c63d86-7c25-11e5-8f2d-4a1e013e9e47.png)
 ![](https://cloud.githubusercontent.com/assets/14894725/10747593/24cab726-7c25-11e5-8f4e-a37011afc661.jpg)
 ![](https://cloud.githubusercontent.com/assets/14894725/10747594/24cacbbc-7c25-11e5-95b1-72834e98ab7c.PNG)
![](https://cloud.githubusercontent.com/assets/14894725/10747595/24cf7aa4-7c25-11e5-9f51-47d7d7907825.PNG)
Due to the hysteresis resistor, the voltage cutoff occurs at a lower resistance than expected when the battery is discharging. To fix this problem, the circuit was redesigned (above) with a 50k trimmer potentiometer to be implemented for iteration 1. The trimmer potentiometer can then be used to adjust the discharging cutoff voltage to 3.0V. The hysteresis action performed properly, because the power would turn back on at a higher voltage when the battery would be charging. Also, there was a problem with a via intersecting with an unintended trace. The layout was addressed to fix this.