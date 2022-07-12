## 6.1 3D MODELLING

### 3D MODELLING OF EACH SUBSYSYTEM
![Large container](https://user-images.githubusercontent.com/105161655/176419336-6523d780-2a8f-4590-8570-d864a4e0ae1a.jpeg)
![mini box](https://user-images.githubusercontent.com/105438777/176003075-366414f9-81cc-41c4-bb3c-adbca52364d0.png)
![pulley](https://user-images.githubusercontent.com/105438777/176003108-31f80ac5-daea-48c1-aa3c-9df99bb8103b.png)


![slider crank](https://user-images.githubusercontent.com/105438777/176002931-239255e0-1293-46a0-b4e2-13a88287238f.png)

### ASSEMBLY OF ENTIRE SUBSYSYTEM
![WhatsApp Image 2022-06-29 at 4 13 47 PM (1)](https://user-images.githubusercontent.com/105161655/176419808-3342a4c4-12d5-4679-bf80-514e6e39a25a.jpeg)


## 6.2 CIRCUIT DIAGRAM

### DC MOTOR SUBSYSTEM
<img width="1290" alt="Screenshot 2022-06-26 at 10 40 32 PM" src="https://user-images.githubusercontent.com/105427406/176126875-72644c41-8972-45a1-b619-32fd7d799abb.png">

### DISPLAY AND SOUND SUBSYSTEM WITH RTC MODULE
<img width="900" alt="Screenshot 2022-06-28 at 12 43 33 PM" src="https://user-images.githubusercontent.com/105427406/176127158-ac09a3d0-be46-4c73-a5ef-9b1a79ece9a9.png">

## INTEGRATION OF ALL SUBSYSTEM (WITH WATER LEVEL SENSOR AND KEYPAD MATRIX)
<img width="899" alt="Screenshot 2022-06-28 at 1 52 54 PM" src="https://user-images.githubusercontent.com/105427406/176131119-55efe6ec-d3e2-4e60-a16f-6ad89a86965f.png">




## 6.3 FLOW CHART





![flowchart3 29062022](https://user-images.githubusercontent.com/105161655/176348767-819d9b8c-8ba7-45ca-b9d1-9e5fbe66a713.jpg)

![flowchart2 29062022](https://user-images.githubusercontent.com/105161655/176348771-3720dd26-adb0-42c0-8a1a-f1192ac547f1.jpg)

![flowchart1 29062022](https://user-images.githubusercontent.com/105161655/176348773-a15ab5f7-e629-4dce-9024-26b596ca15e7.jpg)






## 6.4 BILL OF MATERIALS(BOM) 

### BOM ( Water filling unit ) 
 Sl.NO | Part name | Material with which part is made | Description of part |  Quantity | Price |
|-------|-----------|----------------------------------|---------------------|-----------|-------|
|1|DC motor(60 rpm)|Cast iron or steel|To tilt the container|1|Rs.157|
|2|Pulley Wheel 6cm Dia. x 2cm Width|Pressed steel|To support the string|1|Rs.69|
|3|Ball cock|Plastic|To control the water flow |1|Rs.120|
### BOM (Pouring unit) 
| Sl.NO | Part name | Material with which part is made | Description of part |  Quantity | Price |
|-------|-----------|----------------------------------|---------------------|-----------|-------|
|1|Pulley Wheel 6cm Dia. x 2cm Width|Pressed steel|To support the string|1|Rs.69|
|2|DC motor(60 rpm)|Cast iron or steel|To tilt the container|1|Rs.157|
|3|Water level depth detection sensor|Stainless steel|To sense the water level|1|Rs.39|
### BOM( Display unit) 
| Sl.NO | Part name | Material with which part is made | Description of part |  Quantity | Price |
|-------|-----------|----------------------------------|---------------------|-----------|-------|
|1|DS1307 Real time clock (RTC) Module||To set alarm and display time|1|Rs.200|
|2|LCD display(16*2)|semiconductor|To display|1|Rs.395|
|3|4*4 Matrix 16 push buttons keyboard  module|Thin flexible membrane and stainless steel|To stop the process|1|Rs.99|
|3|PCB mounted active buzzer module||To produce sound|1|Rs.49|

### Bill of materials
| Sl.NO | Part name | Material with which part is made | Description of part |  Quantity | Price |
|-------|-----------|----------------------------------|---------------------|-----------|-------|
|1|Arduino mega 2560 board| |It is used to control the system|1|₹1400|
|2|Jumper wires|lead-free tin-plated annealed copper|used for connection|20|Rs.50|
|3|Water level depth detection sensor|Stainless steel|To sense the water level|1|Rs.39|
|4|LCD display|semiconductor|To display|1|Rs.395|
|5|4*4 Matrix 16 push buttons keyboard  module|Thin flexible membrane and stainless steel|To stop the process|1|Rs.99|
|6|Pulley Wheel 6cm Dia. x 2cm Width|Pressed steel|To support the string|2|Rs.69|
|7|DC motor(60 rpm)|Cast iron or steel|To tilt the container|2|Rs.157|
|8|Acrylic sheet(60*60cm)|Polymethyl Methacrylate|To make outer covering|
|9|Breadboard||To make connections|1|Rs.60|
|10|DS1307 Real time clock (RTC) Module||To set alarm and display time|1|Rs.200|
|11|Resistor (10kohm) ||To lower the current flow|4 |Rs.8
|12|Push buttons||For setting|4|Rs.48|
|13|PCB mounted active buzzer module||To produce sound|1|Rs.49|
|14|LED|||1|Rs.2|
## 6.5 MECHANISMS AND RESOURCE SPECIFICATIONS
### 6.5.1 Motor sizing for pushing and pulling the ball cock. 
Volume of side part=9.6774 cm3.


Volume of lower part=0.7258 cm3.

Total volume=39.4354 cm3.

Mass=54.4354 g.

Force(ignoring value of g) =54.4354.
Torque=1.3822Kg-cm.

Factor of safety=1.5.

Torque=2.0733 kg-cm.

Therefore 60 rpm dc motor is enough.
A 12v adaptor is needed.
### 6.5.2 Motor for tilting the container:

Volume of small container=116.4 cm3. 
Density of acrylic sheet=1.18 g/cm3.
Mass=137.352 g. 

Force(ignoring g) =137.352.


Torque=0.686 kg-cm.

Factor of safety=1.5

Torque=1.029 kg-cm.

Therefore, 30 rpm dc motor is enough. 
A 12v adaptor is needed.

## 6.6 3D MODEL
[TEAM 12 MODEL 3D.zip](https://github.com/I-Division-2021-2022-Even/Repo-12/files/8994554/TEAM.12.MODEL.3D.zip)


