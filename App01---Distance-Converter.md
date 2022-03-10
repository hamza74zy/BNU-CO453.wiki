## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements 
### Basic Features (45%)
The application should:-

1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Output an error message for an invalid distance entered
4. Convert that distance into feet
5. Output the equivalent distance in feet
6. Input a distance in feet and convert it to miles     
7. Input a distance in miles and convert it to metres     

The input and output should accept numbers that include the decimal point.     
This app can use the fact that 1.0 miles is exactly 5280 feet.      
This app can use the fact that 1.0 miles contains 1609.34 metres     

### Advanced Features (75%)
To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

8. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
9. Prompt the user to select which unit to convert to (Miles, feet or Metres)
10. Convert the from distance entered into the to distance using the selected units.
11. Output the distance in the to distance units.     

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

12. A Mobile Phone App version of the distance converter or
13. A console version that offers a choice of at least 6 different units of length 
([See Unit Converters](https://www.unitconverters.net/))

## UML Design
### Activity Diagram

![Activity Diagram](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App01-Images/AD_MilesToFeet.jpg)
![Activity Diagram](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App01-Images/ActivityDiagram.jpg)
### Class Diagram
*The student should add a Class diagram of their completed App01 here*
![Screen Shot](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App01-Images/UMLClassDiagram.png)
## Required Screen Shots
### Screen Shot 1 
One Sample Conversion with valid data
*The student must replace this screen shot with a similar one containing their name.*

![Screen Shot](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App01-Images/miles%20to%20feet.png)
### Screen Shot 2 
Entering an invalid distance. 
This should show a user entering an invalid number (a negative number or a number containing letters or symbols)
and the system display a sensible error message and prompts the user again.
![Screen Shot](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App01-Images/invalid%20n.png)
### Screen Shot 3
Entering an invalid choice of distance unit.
If choices of distance units are 1 to 3 then entering 4 should lead to an error message and a repeated request for a choice.

![Screen Shot](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App01-Images/invalide%20n%201-3.png)

### Screen Shot 4
### _Feet to Miles_
![Screen Shot](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App01-Images/feet%20to%20miles%20n.2.png)
### _Miles to Metres_
![Screen Shot](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App01-Images/miles%20to%20metres%20n3.png)
### _Metres to Miles_
![Screen Shot](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App01-Images/metres%20to%20miles%20n.4.png)
### _Feet to Metres_
![Screen Shot](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App01-Images/feet%20to%20metres%20.5.png)
### _Metres to Feet_
![Screen Shot](https://github.com/hamza74zy/BNU-CO453/blob/master/ConsoleAppProject/Images/App01-Images/metres%20to%20feeet%20n.6.png)

## Feature Testing
### Unit Testing (50% of Testing)
For the advanced features there should be 6 unit tests and the screen shot below should be replaced to show all 6 tests.

![Unit Testing](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/UnitTests-App01.jpg)

*This screen shot needs replacing by the students own unit testing*

### Valid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 2.0 | 10560 | 10560 | Pass |
| 02 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | Pass |
| 03 | Miles to Metres | metres = 2.0 | 3218.69 | 3218.69 | Pass |
| 04 | Metres to Miles | metres = 3218.69 | 2.0 | 2.0 | Pass |
| 05 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | Pass |
| 06 | Feet to Metres | feet = 6.56168 | 2.0 | 2.0 | Pass |

### Invalid Black Box
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message & repeat| Error Message from VS | System.FormatException: 'Input string was not in a correct format.' |
| 02 | Invalid distance | miles = -50 | Error Message & repeat | Error Message | Error Message 'Invalid input' but program is still running with NoUnit as the chosen unit |
| 03 | Invalid unit choice | choice = 55 | Error Message & & repeat | Error Message | Error Message 'Invalid input' but program is still running with NoUnit as the chosen unit |

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. Add more units to convert as the conversion is limited to three units only
2. Add an exit option on the menu.
3. Improve the interface of the calculator
4. Multiple conversion. The conversion would continue until the user choose exit option
5. Need validation input to stop the program when there is an error

