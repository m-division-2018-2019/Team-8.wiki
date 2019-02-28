# Conceptual design
### __The objectives of our design are__
### 1)Unambiguity
### 2)Battery life
### 3)Portable
### 4)Automation/Manual mode

##  Weightages for the stated objectives
|Objectives|Weightage|## 
|-----|----|
|Unambiguity| 10   |
|Battery Life|  8  |
|Portable|  7 |
|Automation/Manual mode| 5   |
   
## PUGH Chart
|**Objectives**|**Weightage**|**Design Idea 1**|**Design Idea 2**|**Design Idea 3**|**Design Idea 4**|
|------|------|------|-------|------|-------|
|Unambiguity|10|Datum|++|-|+|
|Battery Life|8|Datum|-|-|++|
|Portable|7|Datum|++|++|-|
|Automation/Manual mode|5|Datum|-|-|--|
|+Score| |0|34|14|26|
|-Score| |0|-13|-23|-17|
|Total|  |0|21|-9|9|

### The Best Concept selected is Design Idea 2

## Justifications
|Design Idea No|Objective|Score given|Justification|
|--------------|---------|-----------|-------------|
|1|Unambiguity|Datum||
| |Battery life|Datum||
| |Portable|Datum||
| |Automation/Manual mode|Datum||
|2|Unambiguity|+20|This design is efficient and their will be no errors while printing as there will be only one pin used, therefore there will be less confusion.|
| |Battery Life|-8|There is no battery used in this design and it depends on the battery of the input device.|
| |Portable|14|This design is a bit smaller in size, and the components used are less in number. So it is easy to carry.|
| |Automation/Manual mode|-5|In this design there is no bluetooth technology and the message should be passed through manually.|
|3|Unambiguity|-10|The piston used in this design may fail to prick deeply sometimes, So it may make confusion.|
| |Battery Life|-8|In this design battery is not used. So the components entirely depend on the battery of the input device. So machine fails to work for the long period. |
| |Portable|14|The components used in this device are light in weight. The rack and pinon are made up of fibre .So it is easy to carry. |
| |Automation/Manual mode|-5|In this design input is completely operated by manual mode. So, it is less automatic as in compared  to datum.|
|4|Unambiguity|10|As there is a single pin in this technology. We can observe less errors or no errors in the output and the linkage mechanism is more efficient.|
| |Battery Life|16|There is a usage of separate battery in this design so the machine will work for the prolonged period.|
| |Portable|-7|The machine is a bit bulky in nature as there is a usage of iron rollers. So, it is very difficult to move from one place to another.|
| |Automation/Manual mode|-10|Insertion of the paper should be done manually, So it is less automotive in nature. |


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
|1|Vertical motion unit|
|2|Horizontal motion unit|
|3|pricking unit|
|4|Paper motion unit|

# Interaction details:

Material Interaction:Solids,Liquids,Gases that flow from one sub system to next.

Energy Interaction:Energies that must be transmitted or shielded between sub systems.

Data Interactions:Signals (tactile, acoustic, electrical, visual, etc.) that must be processed from one sub system to next.

Spatial Interactions: Geometrical dimensions, degrees of freedom, tolerances and constraints that must be maintained between the sub systems.

|Vertical motion unit | | | | 
|------|-------|------|-----|
| |Horizontal motion unit|pricking unit|Paper motion unit|
|Energy Interaction|0|0|0|
|Data Interaction|0|0|0|
|Material Interaction|0|0|0|
|Spatial Interaction|1|1|0|

Explanation:

Vertical motion unit will have a spatial interaction with  a Horizontal motion unit and pricking unit.Because they all are arranged spatially in one plane of wood .




|Horizontal motion unit| | | | 
|------|-------|------|-----|
| |Vertical motion unit|pricking unit|Paper motion unit|
|Energy Interaction|0|0|0|
|Data Interaction|0|0|0|
|Material Interaction|0|0|0|
|Spatial Interaction|1|1|0|

Explanation:

Horizontal motion unit will have a spatial interaction with  a vertical motion unit and pricking unit.Because they all are arranged spatially in one plane of wood .


|pricking unit| | | | 
|------|-------|------|-----|
||Vertical motion unit|Horizontal motion unit|Paper motion unit|
|Energy Interaction|0|0|0|
|Data Interaction|0|0|0|
|Material Interaction|0|0|1|
|Spatial Interaction|1|1|0|

Explanation:

Pricking unit will have spatial interaction with Vertical motion unit and Horizontal motion unit because they all are arranged or connected spatially.It also have Material interaction with Paper motion unit because to make dots on the paper.



| Paper motion unit| | | | 
|------|-------|------|-----|
||Vertical motion unit |Horizontal motion unit|pricking unit|
|Energy Interaction|0|0|0|
|Data Interaction|0|0|0|
|Material Interaction|0|0|1|
|Spatial Interaction|0|0|1|

Explanation:
Paper motion unit will have Material Interaction and Spatial Interaction with pricking unit because as the paper moves there will be a interaction between the paper and pin(solid).  


Components hirerachy :
|-|-|
|Vertical motion unit|1. Two stepper motors.|
|                    |2. Belt.|
|                    |3. Wheel.|
|                    |  4. Rods.|

|Horizontal motion unit|1. Stepper motor.|
|                        |2.Wheel.|
 |                     | 3. Belt.|
                    
|Pricking unit|1. Two springs.|
|              | 2. Dc motor.|
 |             | 3.Pin| 

|Paper motion unit|1. Roller.|
|                   |2.Braille paper.
|                  | 3.Stepper motor.| 
