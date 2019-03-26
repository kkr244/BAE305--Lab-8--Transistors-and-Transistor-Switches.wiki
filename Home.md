# Lab 8-Transistors and Transistor Switches
# By: Kennedy Krieg, Payton Suellentrop, Courtney Conklin
# Summary 
The purpose of this lab was to learn about how transistors can be used as switches and current control devices. 
# Materials 
* 270 Ohm resistor, 1 kOhm resistor, and 2.2 Ohm resistor 
* LED
* transistor
* fan 
* Arduino
# Assembly Procedure
Circuit 1 Diagram

![](http://i350.photobucket.com/albums/q405/kkr244/lab%208%20circuit%201_zps5sfozdlu.jpg)

Circuit 2 Diagram

![](http://i350.photobucket.com/albums/q405/kkr244/lab%208%20circuit%202_zpsyuuxfypo.jpg)

Circuit 3 Diagram

![](http://i350.photobucket.com/albums/q405/kkr244/lab%208%20circuit%203_zpsrfzfaean.jpg)

Circuit 4 Diagram

![](http://i350.photobucket.com/albums/q405/kkr244/lab%208%20circuit%204_zpsopot0td7.jpg)

Circuit 5 Diagram

![](http://i350.photobucket.com/albums/q405/kkr244/lab%208%20circuit%205_zpskhr5dq1i.jpg)

# Test Results 
Table 1: Nominal vs Actual Resistor Value 

![](http://i350.photobucket.com/albums/q405/kkr244/lab%208%20table%201_zpswitxbv40.jpg)

Circuit 1, Table 2: Normal Switch- LED; switches an LED directly connected to a switch

![](http://i350.photobucket.com/albums/q405/kkr244/lab%208%20circuit%201%20table%201_zps348iqfww.jpg)

Circuit 2, Table 3: Transistor Switch- LED; switches and LED connected through a transistor

![](http://i350.photobucket.com/albums/q405/kkr244/lab%208%20circuit%202%20table_zpsjljwuzg6.jpg)

Circuit 3, Table 4: Current Control Transistor- LED; Controlling LED current through a transistor

![](http://i350.photobucket.com/albums/q405/kkr244/lab%208%20circuit%203%20table_zpshrcsfbca.jpg)

Circuit 3, Graph 1: 

<img width="543" alt="Screen Shot 2019-03-25 at 9 08 50 PM" src="https://user-images.githubusercontent.com/46691831/54964293-4aa0d180-4f42-11e9-8411-a105c9ad4557.png">



Circuit 4, Table 5: Transistor Switch- Motor; turning a motor on and off through a transistor

![](http://i350.photobucket.com/albums/q405/kkr244/lab%208%20circuit%204%20table_zpszzukyfiq.jpg)

Circuit 5, Table 6: Current Control Transistor- LED; controlling a motor current and speed through a transistor

![](http://i350.photobucket.com/albums/q405/kkr244/lab%208%20circuit%205%20table_zpseoeunodv.jpg)

Circuit 5, Graph 2: 

<img width="557" alt="Screen Shot 2019-03-25 at 9 10 38 PM" src="https://user-images.githubusercontent.com/46691831/54964358-850a6e80-4f42-11e9-802d-d1e650b7426f.png">



Circuit 5 Code:

![](http://i350.photobucket.com/albums/q405/kkr244/lab%208%20circuit%205%20code_zpsk3vnrkg0.jpg)

# Discussion 
1. How does the current through the button compare between circuits 1 and 2?
- The current through the button for circuits 1 and 2 were the same based on our calculations and measurements. 
2. What is the voltage drop (VCE) across the transistor (Q1) when the LED is on? In this state, the transistor should be operating in the saturation region. The datasheet mentions a maximum voltage drop (VCE) of 1.2V. We would actually like a much smaller value, such as the fraction of a volt that you measure across the switch, S1, when it is pressed. How does your measured VCE  compare to the ideal or the maximum listed in the datasheet?
- The voltage drop across Q1 when the LED is on is .024 V. The measure VCE  value that was measured was less than the ideal or maximum listed in the data sheet. 
3. What is the voltage drop (VCE) across the transistor (Q1) when the motor is on? How does this compare with the circuit that switched the LED?
- The voltage drop across the transistor is .091V. This value is higher than the voltage drop in the circuit that switched the LED. 
 4. How much current is going through the motor? How does this compare to the current that the LED circuit used? If the switch was only just barely able to meet the current requirements of the LED, could it support the motor directly or would the transistor switch be required?
- There is .01813678 Amps going through the motor, which is more current than the LED circuit used. The switch would not be able to support the motor directly and would require the transitor switch instead in order to provide enough current for the LED. 
5. How does the gain and saturation voltage vary between the circuit configurations?
- The saturation voltage was lowest for circuit one which contained a normal switch. The saturation voltage increased as each new circuit was built. For example, circuit 5 had the largest saturation voltage of 1.187 volts. This specific circuit consisted of controlling the motor current and speed through a transistor. In circuit 3, the gain for when the LED was bright was 1.70176 volts whereas for circuit 5, the gain voltage was 4.0414 volts. The trend that was seen for the saturation voltage is similar to the trend that can be seen with the gain, where as circuit 5 had the largest gain. Both of these circuits consisted of a transitor switch which allowed us to measure the gain. Based on the given information and data in the lab, the values for the saturation voltage and the gain stayed within the maxiumum and minimum values provided. 