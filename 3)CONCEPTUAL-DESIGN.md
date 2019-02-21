# Task 2.1
Developing a refreshable braille generating machine which embosses the braille with no ambiguity,which has a good battery life,which is portable and has either automation or manual mode of traversing.
It should be light weight machine so that it can be easy to carry,the input data must be given through the smartphone,the speed of the braille embossment must be a hole embossed per second. The machine must be able to generate the braille dots of diameter range of 1.44mm to 1.6mm and height should be in the range 0.46mm to 0.6mm.
The machine should be movable to print the sentence in one line,it must sense the presence of a paper,it must be able to emboss in English language,must be able to print uni code characters and numeric codes.The machine must give a error message as the output if it is unable to convert text to braille.While inputting the text the machine must be able to read the nullcharacter to understand the completion of a word without printing it,pressing enter button can also be the option.
# Task 2.2
|sl.no|Inputs|Output|
|-|-|-|
|1.|Electricity|Braille|
|2.|Text|Sense notification|
|3.|code|Transliteration|
|4.|sensor|completion notification|

# Black box representation

![](https://user-images.githubusercontent.com/47137650/52959657-bda3af00-33bc-11e9-80c5-e65be3536391.jpg)

# Functions of the system 
### 1. Accepting the text from the smartphone.
### 2.Conversion of text to code.
### 3.Conversion of ascii value of code to braille.
### 4.Embossing braille dots.

![rev](https://user-images.githubusercontent.com/47137650/52970766-0702f700-33db-11e9-9b34-61069b68dc62.jpg)
# Glass box representation
![review](https://user-images.githubusercontent.com/47137650/52972079-b17d1900-33df-11e9-8708-f5329a4dfad4.jpg)

# Morphological chart
|sl.no|Function|Mean1|Mean2|Mean3|
|-|-|-|-|-|
|1.|power supply|Ac supply|solar power|Battery source|
|2.|Accepting the input|normal text|ascii value of braille|microphone|
|3.|Conversion|Binary code|Sound hypothesis|Transistors,Relays,registers|
|4.|Embossment of braille| End effector(solenoid)|Movable conveyor belt|roller mechanism|
|5.|Notification|paper sense using sensors|completion sense|buzzers to notify|
# DESIGNS
## Design 1
![github1](https://user-images.githubusercontent.com/47137799/53145103-f3b37f80-35c4-11e9-8f74-c12f39cab901.png)
## Design 2
![design 2](https://user-images.githubusercontent.com/47137799/53153746-1357a180-35df-11e9-9c20-d55eba95daec.jpg)
## Design 3
![design 3](https://user-images.githubusercontent.com/47137799/53154007-b3adc600-35df-11e9-9fe0-2e7d9e3020fa.jpg)
## Design 4
![design 4](https://user-images.githubusercontent.com/47137799/53154600-2f5c4280-35e1-11e9-8a6b-d69b6b99b466.jpg)

