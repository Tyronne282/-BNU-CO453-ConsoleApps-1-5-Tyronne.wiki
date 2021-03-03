# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.
## Features
1. Output a heading and a introduction explaining the application
1. Allow the use a choice of imperial (weight in stones and pounds, height in feet and inches) or metric units (weight in Kg, and height in metres)
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
4. Outputs the WHO (World Health Organisation) weight status as illustrated below
5. Displays a message explaining to BAME groups their extra risks.
6. A Mobile Phone App version of the calculator

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |
## Design
### UML Activity Diagram

![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App02_ActivityDiagram.jpg)

### UML Class Diagram (10 Marks)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App%2002%20Class%20diagram.JPG)

## Testing
### Console Screen Shots (12 Marks)
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    
    
![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/BMI%20Imperial%20Console%20App%20Test.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/BMI%20Metric%20Console%20Test.JPG)
### Web Screen Shots (12 Marks)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/WebApp%20Main%20Page.JPG)
   
![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/WebAppScreenShot%20App02%20Test%20Metric%20Test.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/WebApp%20HealthMessage.JPG)

    
### BMI Chart Used
![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)
### Black Box **OR** Unit Tests (48 Marks)

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Display BAME message | weight = 60kg height = 155cm | BMI = 24 and shows BAME message | works as expected | |
| 02 | Invalid unit choice | choice = 12 | Error Message | Works as expected | |
| 03 | Invalid unit choice number | choice = "Imperial" | Error Message | Works as expected | |
| 04 | Invalid weight | weight = -50kg | error message | works as expected | |
| 05 | Invalid height | height = -100cm | error messgae  | works as expected | |
| 06 | Invalid weight | weight = 500kg | error messsage | works as expected | |
| 07 | invaild height | height = 1000cm | error message | works as expected | |

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App%2002%20Extra%20Testing.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App%2002%20extra%20testing%20part%202.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App02%20UnitTest.JPG)

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Add an advice message on how someone can move from overweight/obese down to the normal range. Also if someone is a bodybuilder is to take the BMI index value with a grain of salt. 
2. Have a menu selection to pick from Imperial System and Metric System.
3. Have the results and health message load at the bottom of the same page where you select the different weight systems 
4. Allow the web app to allow decimal places and people aren't going straight 50kg or 65 kg 
5. Add in a picture of the BMI chart to visual help people. 