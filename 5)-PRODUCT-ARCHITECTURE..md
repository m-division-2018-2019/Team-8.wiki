# Function Tree
![img_20190221_205625](https://user-images.githubusercontent.com/47137799/53180731-3c4a5780-361c-11e9-8bc9-44425db5f55a.jpg)

## Functions and Subfunctions
|Function|Subfunction|
|-|-|
|1.Accepting the input|Accepting the text|
| |Indication for the acception of input|
|2.Converting text to braille code|Translation|
| |Submission of ascii value|
|3.Printing the braille code|Placing the pin at right position|
| |Indication of completion of printing|
| |Error notification|

## Clustring of the system

![img_20190221_205805](https://user-images.githubusercontent.com/47137799/53181215-28ebbc00-361d-11e9-9d52-688e2948a66d.jpg)

# Sub Systems list:
|Sl.No|Sub System Name|
|-----|-----|
|1|Input accepting unit|
|2|Input conversion unit|
|3|Mechanical unit|
|4|Printing unit|

# Interaction details:

Material Interaction:Solids,Liquids,Gases that flow from one sub system to next.

Energy Interaction:Energies that must be transmitted or shielded between sub systems.

Data Interactions:Signals (tactile, acoustic, electrical, visual, etc.) that must be processed from one sub system to next.

Spatial Interactions: Geometrical dimensions, degrees of freedom, tolerances and constraints that must be maintained between the sub systems.

|INPUT ACCEPTING UNIT | | | | 
|------|-------|------|-----|
| |Input conversion unit|Mechanical unit|Printing unit|
|Energy Interaction|0|0|0|
|Data Interaction|1|0|0|
|Material Interaction|0|0|1|
|Spatial Interaction|0|0|0|

Explanation:

This unit sends data to Input conversion unit.And there is an interaction of paper with printing unit.




|INPUT CONVERSION UNIT| | | | 
|------|-------|------|-----|
| |Input accepting unit|Mechanical unit|Printing unit|
|Energy Interaction|0|0|0|
|Data Interaction|1|1|0|
|Material Interaction|0|0|0|
|Spatial Interaction|0|0|0|

Explanation:

There will be an interaction of data and electrical signals with Input accepting unit and Mechanical unit.


|MECHANICAL UNIT| | | | 
|------|-------|------|-----|
| |Input accepting unit |Input conversion unit|Printing unit|
|Energy Interaction|0|0|1|
|Data Interaction|0|1|0|
|Material Interaction|0|0|0|
|Spatial Interaction|0|0|1|

Explanation:

There will be spatial interaction and interaction of energy  with printing unit as motors has move.



|PRINTING UNIT| | | | 
|------|-------|------|-----|
| |Input accepting unit|Input conversion unit|Mechanical unit|
|Energy Interaction|0|0|1|
|Data Interaction|0|0|0|
|Material Interaction|1|0|0|
|Spatial Interaction|0|0|1|

Explanation:

There will be a interaction of braille paper with Input as to be accepting unit which has to be printed.



