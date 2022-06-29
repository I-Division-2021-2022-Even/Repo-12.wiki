## 6.1 3D MODELLING

### 3D MODELLING OF EACH SUBSYSYTEM
![large container](https://user-images.githubusercontent.com/105438777/176002807-ecc23288-2fa2-4e73-bbc1-bc8031a4029b.png)
![mini box](https://user-images.githubusercontent.com/105438777/176003075-366414f9-81cc-41c4-bb3c-adbca52364d0.png)
![pulley](https://user-images.githubusercontent.com/105438777/176003108-31f80ac5-daea-48c1-aa3c-9df99bb8103b.png)


![slider crank](https://user-images.githubusercontent.com/105438777/176002931-239255e0-1293-46a0-b4e2-13a88287238f.png)

### ASSEMBLY OF ENTIRE SUBSYSYTEM

![view 2](https://user-images.githubusercontent.com/105438777/176003450-bf16b70c-e470-41d0-af20-5f55eea08720.png)

## 6.2 CIRCUIT DIAGRAM

### DC MOTOR SUBSYSTEM
<img width="1290" alt="Screenshot 2022-06-26 at 10 40 32 PM" src="https://user-images.githubusercontent.com/105427406/176126875-72644c41-8972-45a1-b619-32fd7d799abb.png">

### DISPLAY AND SOUND SUBSYSTEM WITH RTC MODULE
<img width="900" alt="Screenshot 2022-06-28 at 12 43 33 PM" src="https://user-images.githubusercontent.com/105427406/176127158-ac09a3d0-be46-4c73-a5ef-9b1a79ece9a9.png">

## INTEGRATION OF ALL SUBSYSTEM (WITH WATER LEVEL SENSOR AND KEYPAD MATRIX)
<img width="899" alt="Screenshot 2022-06-28 at 1 52 54 PM" src="https://user-images.githubusercontent.com/105427406/176131119-55efe6ec-d3e2-4e60-a16f-6ad89a86965f.png">




## 6.3 FLOW CHART






<img width="463" alt="flowchart2 29062022" src="https://user-images.githubusercontent.com/105161655/176348544-d191a5d9-b560-46a4-a5f8-42fd6291919e.png">
<img width="421" alt="flowchart3 29062022" src="https://user-images.githubusercontent.com/105161655/176348547-3f872193-deb6-43ce-a488-169f3e30d298.png">
<img width="158" alt="flowchart1 29062022" src="https://user-images.githubusercontent.com/105161655/176348549-90606a31-e0d0-4c55-8519-df2675238dd4.png">




## 6.4 BILL OF MATERIALS(BOM) 

### BOM ( Water filling unit ) 
 Sl.NO | Part name | Material with which part is made | Description of part |  Quantity | Price |
|-------|-----------|----------------------------------|---------------------|-----------|-------|
|1|DC motor|Cast iron or steel|To tilt the container|1|Rs.157|
|2|Pulley Wheel 6cm Dia. x 2cm Width|Pressed steel|To support the string|1|Rs.69|
|3|Ball cock|Plastic|To control the water flow |1|Rs.120|
### BOM (Pouring unit) 
| Sl.NO | Part name | Material with which part is made | Description of part |  Quantity | Price |
|-------|-----------|----------------------------------|---------------------|-----------|-------|
|1|Pulley Wheel 6cm Dia. x 2cm Width|Pressed steel|To support the string|1|Rs.69|
|2|DC motor|Cast iron or steel|To tilt the container|1|Rs.157|
|3|Water level depth detection sensor|Stainless steel|To sense the water level|1|Rs.39|
### BOM( Display unit) 
| Sl.NO | Part name | Material with which part is made | Description of part |  Quantity | Price |
|-------|-----------|----------------------------------|---------------------|-----------|-------|
|1|DS1307 Real time clock (RTC) Module||To set alarm and display time|1|Rs.200|
|2|LCD display|semiconductor|To display|1|Rs.395|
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
|7|DC motor|Cast iron or steel|To tilt the container|2|Rs.157|
|8|Acrylic sheet|Polymethyl Methacrylate|To make outer covering|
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

Therefore 60 rpm motor is enough.

### 6.5.2 Motor for tilting the container:

Volume of small container=116.4 cm3. 
Density of acrylic sheet=1.18 g/cm3.
Mass=137.352 g. 

Force(ignoring g) =137.352.


Torque=0.686 kg-cm.

Factor of safety=1.5

Torque=1.029 kg-cm.

Therefore, 60 rpm motor is enough. 


## 6.6 3D MODEL
[TEAM 12 MODEL 3D.zip](https://github.com/I-Division-2021-2022-Even/Repo-12/files/8994554/TEAM.12.MODEL.3D.zip)


