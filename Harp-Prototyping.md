##Main Control Board
 
A placeholder circuit board was created to test the mounting and vibration response of the main control board cavity.
 
As seen here, the board mounts snugly in its mounting cavity. This photo was taken after the MOAB was thrown, and it is still mounted firmly in its cavity.
 
Here is a view of the main control board mounting cavity without the control board or wiring.

 
###Speaker and LED Array
 
The speaker’s mounting recess.
 
The LED array’s mounting recess.
 
Both mounting recesses and their respective wiring through-holes can be seen here, connecting the I/O devices to the main control board 
 
###Wiring
 
Wiring holes for the IR devices connect the main control board mounting cavity to the exterior of the MOAB housing.
 
###Battery
 
This view shows the battery mounting cavity in the bottom section of the MOAB housing.
 
The battery fits nicely in its mounting cavity.

 
##Improvements

###Housing Dimensions
 
Cutting our foam material on the lathe has produced a sloppy edge and a generally unprofessional appearance. However, the material is only available in a 6 inch diameter. Since trimming down the outer diameter of the foam into a circular shape is unrealistic with our current machine shop equipment, our housing can be trimmed down with straight cuts to fit in a 5 inch cube. The sharp edges can be rounded off with a dremel tool if need be, but for now we will plan for an octagonal shape for the next revision.


###Battery
The battery will be semi-permanently mounted in its cavity with a Velcro pad for the next revision, and the charging system will be permanently mounted in the bottom section of the housing so that both the battery and the control board can be plugged into it and the mini-USB charging port is accessible from the outside of the housing.

###Wiring Trenches
Wiring for the battery, charging system, IR devices, and RGB receiver will run through wiring trenches from the respective mounting cavities to their external mounting recesses. Wiring for the speaker and LED array will run through wide wiring holes from the top of the assembly to the main control board cavity.

###PCB Layout
The PCB dimensions will be driven by the final size of our Integration II board. However, given the current dimensions of our Integration I layout, it appears that the housing will have ample space for mounting the final control board. Peripheral devices (speaker, LED Array, charging system, IR LEDs and receiver, and RGB detector board) will connect to the main board via JST connectors and other specialized connectors for the LED array as needed. All peripheral devices will be mounted permanently with superglue and/or JB Weld epoxy, but the main control board will be connecterized so that it is removable for maintenance and troubleshooting. 
 
All circuits that need to be included on the main control board will fit in a roughly 4” x 3.25” single-sided PCB. The Integration I board will serve as proof of concept for a board that size, but for final integration, we will move many of our components to the bottom copper layer, shrinking the overall footprint of the board considerably. A final board outline of 2.5” x 2.5” is our goal, although with geometric constraints, it may be as large as 3” x 3”.
