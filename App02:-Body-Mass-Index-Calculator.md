## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
6. Allows users a choice of imperial units or metric units 
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.

**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
9. A Mobile Phone App version of the calculator or
10. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
![Imperial BMI Units](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App02/ActivityDiagram.jpg)
### UML Class Diagram (10 Marks)
![Imperial BMI Units](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App02/UML%20Class%20Diagram.png)

## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    
   
Imperial Normal

![BMI Calculator](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App02/Imperial%20Normal%201.png)
Metric Underweight

![BMI Calculator](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App02/Metric%20Underweight%202.png)
 Imperial Overweight

![BMI Calculator](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App02/Imperial%20Overweight3.png)
 Metric Obese Class I

![BMI Calculator](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App02/Metric%20Obese%20Class%20I.png)
 Imperial Obese Class II

![BMI Calculator](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App02/Imperial%20Obese%20Class%20II.png)
 Metric Obese Class III

![BMI Calculator](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App02/Metric%20Obese%20Class%20III.png)
 Console Validation

![BMI Calculator](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App02/Console%20Validation.png)  

### Web Screen Shots 
*Please replace or remove these web example screen shots*    

<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Input.jpg" width="400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Menu.jpg" width=400" />    
<img src="https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/Web_BMI_Output.jpg" width=400" />     
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | 	Underweight max test(metric) | Height = 157,4; Weight = 45,5 | You are underweight | You are underweight (BMI = 18) | Successful |
| 02 | 	Underweight max test (imperial) | Height = 5,2; Weight = 100 | You are underweight | You are underweight (BMI = 18) | Successful |
| 03| 	Underweight min test(metric) | Height = 193; Weight = 45,5 | You are underweight | You are underweight (BMI = 12) | Successful |
| 04 | 	Underweight min test(imperial) | Height = 6,4; Weight = 100 | You are underweight | You are underweight (BMI = 12) | Successful |
| 05 | 	Healthy min test(metric) | Height = 152,4; Weight = 45,5 | Your weight status is normal | Your weight status is normal (BMI = 19) | Successful |
| 06 | 	Healthy min test(imperial) | Height = 5,0; Weight = 100 | Your weight status is normal | Your weight status is normal (BMI = 19) | Successful |
| 07 | 	Healthy max test (metric)) | Height = 193; Weight = 90,9 | Your weight status is normal | Your weight status is normal (BMI = 24) | Successful |
| 08 | 	Healthy max test (imperial) | Height = 6,4; Weight = 200 | Your weight status is normal | Your weight status is normal (BMI = 24) | Successful |
| 09 | 	Overweight min test(metric) | Height = 152,4; Weight = 59,1 | You are underweight | You are overweight (BMI = 25) | Successful |
| 10 |  Overweight min test(imperial) | Height = 5,0; Weight = 130; | You are underweight | You are overweight (BMI = 25) | Successful |
| 11 | 	Overweight max test(metric) | Height = 182,8; Weight = 97,7; | You are underweight | You are overweight (BMI = 29) | Successful |
| 12 | 	Overweight max test(imperial) | Height = 6,0; Weight = 215; | You are underweight | You are overweight (BMI = 29) | Successful |
| 13 | 	Obese Class 1 min test(metric) | Height = 152,4; Weight = 70,5 ; | Your weight status is Obese Class 1 |  Obese Class 1	Your weight status is Obese Class 1 (BMI = 30) | Successful |
| 14 | 	Obese Class 1 min test(imperial) | Height = 5,0; Weight = 155; | Your weight status is Obese Class 1 |  Obese Class 1	Your weight status is Obese Class 1 (BMI = 30) | Successful |
| 15 | 	Obese Class 1 max test(metric) | Height = 152,4; Weight = 79,5; | Your weight status is Obese Class 1 | Your weight status is Obese Class 1 (BMI = 34) | Successful |
| 16 | 	Obese Class 1 max test(imperial) | Height = 5,0; Weight = 175; | Your weight status is Obese Class 1 | Your weight status is Obese Class 1 (BMI = 34) | Successful |
| 17 | 	Obese Class 2 min test(metric) | Height = 152,4; Weight = 81,8; | Your weight status is Obese Class 2 | Your weight status is Obese Class 2 (BMI = 35) | Successful |
| 18 | 	Obese Class 2 min test(imperial) | Height = 5,0; Weight = 180; | Your weight status is Obese Class 2 | Your weight status is Obese Class 2 (BMI = 35) | Successful |
| 19 | 	Obese Class 2 max test(metric) | Height = 152,4; Weight = 90,9; | Your weight status is Obese Class 2 | Your weight status is Obese Class 2 (BMI = 39) | Successful |
| 20 | 	Obese Class 2 max test(imperial) | Height = 5,0; Weight = 200; | Your weight status is Obese Class 2 | Your weight status is Obese Class 2 (BMI = 39) | Successful |
| 21 | 	Obese Class 3 min test(metric) | Height = 152,4; Weight = 93,2; | Your weight status is Obese Class 3 | Your weight status is Obese Class 3 (BMI = 40) | Successful |
| 22 | 	Obese Class 3 min test(imperial) | Height = 5,0; Weight = 205; | Your weight status is Obese Class 3 | Your weight status is Obese Class 3 (BMI = 40) | Successful |
| 23 |  Obese Class 3 max test(metric) | Height = 152,4; Weight = 97,7; | Your weight status is Obese Class 3 | Your weight status is Obese Class 3 (BMI = 42) | Successful |
| 24 | 	Obese Class 3 max test(imperial) | Height = 5,0; Weight = 215; | Your weight status is Obese Class 3 | Your weight status is Obese Class 3 (BMI = 42) | Successful |


*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Add an exit option on the console menu
2. Added suggestion on how to lose weight or gain weight for the underweight and overweight
3. Improve the web interface by putting the result on the same page
4. Add more input for the user including age or gender for more accurate calculation
5. Multiple calculation. The calculation would continue until the user choose exit option