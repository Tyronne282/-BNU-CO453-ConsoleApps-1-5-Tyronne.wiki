# App01: Distance Converter
## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example, it will convert a distance measured in miles into the same distance measured in feet.
## Features Stage 1
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input any valid distance measured in miles
3. Convert that distance into feet
4. Output the equivalent distance in feet
The input and output should accept numbers that include the decimal point, and this app can use the fact that 1.0 miles is exactly 5280 feet.
## Features Stage 2
The application should:-
1. Output a heading with the name of the application and the name of the programmer.
2. Input miles and convert it to feet.
3. Input feet and convert it to miles
4. Input miles and convert it to meters
This app can use the fact that 1.0 miles contain 1609.34 meters
## Features Stage 3
The Application should:
1. Output a heading with the name of the application and the name of the programmer.
2. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
3. Prompt the user to select which unit to convert to (Miles, feet or Metres)
4. Convert the from distance entered into the to distance using the selected units.
5. Output the distance in the to distance units.
## Design: UML Activity Diagram
### Stage 1
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/AD_MilesToFeet.jpg)
### Stage 3
![Activity Diagram](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App01_ActivityDiagram.jpg)
## Design: UML Class Diagram (10 Marks)
*The student should add a Class diagram of the completed App01 here*

![](https://am3pap003files.storage.live.com/y4mRPKZNzsiR0RkpRuxByJ-K16LxNCeR_hmD2CHyJwQclfY3QUgiSvl7-e7PFJUNAf3mp1Oewf84P2zzgqQiHLeMRJ1FM90V6pTJHSq_orBLY5mo5dYwRmaGwgF_pBPano-ET1kehHGhye1XDt0X1p9Zsk1KehRo2D5n82k_q3Fl1bUbocvx2CD4dDwbHlOrN3p?width=293&height=598&cropmode=none)

*This was completed in Visual Studio which cannot display the relationships and therefore gets less marks (2) than the same diagram completed in Visual Paradigm.*
## Testing: Screen Shots (16 Marks)
![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App01%20MilesToFeet.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App01%20MilesToFeetTest2.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App01%20FeetToMiles.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App01%20MilestoMetres.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App01%20MetrestoMiles.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App01%20FeetToMetres.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App01%20MetresToFeet.JPG)

## Testing: Invalid Data 
![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App01%20Invaild%20Data%20Test.JPG)
## Unit Testing (24 Marks)
![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/ConsoleApp.Test.DistanceConverter.JPG)

*This screenshot needs replacing by the students own unit testing*
## Testing: Black Box (30 Marks)
## Valid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Miles to Feet | miles = 1.0 | 5280 | 5280 | Works as expected |
| 02 | Miles to Feet | miles = 2.0 | 10560 | 10560  | Works as expected |
| 03 | Feet to Miles | feet = 5280 | 1.0 | 1.0 | Works as expected |
| 04 | Feet to Miles | feet = 10560 | 2.0 | 2.0 | Works as expected |
| 05 | Miles to Metres | miles = 1.0 | 1609.34 | 1609.34 | Works as expected |
| 06 | Miles to Metres | miles = 2.0 | 3218.69 | 3218.69 | Works as expected |
| 07 | Metres to Miles | metres = 1609.34 | 1.0 | 1.0 | Works as expected |
| 08 | Miles to Metres | metres = 3218.69 | 2.0 | 2.0 | Works as expected |
| 09 | Metres to Feet | metres = 1.0 | 3.28084 | 3.28084 | Works as expected |
| 10 | Metres to Feet | metres = 2.0 | 6.56168 | 6.56168 | Works as expected |
| 11 | Feet to Metres | feet = 3.28084 | 1.0 | 3.28084 | Works as expected |
| 12 | Feet to Metres | feet = 6.56168 | 2.0 | 6.56168 | Works as expected |

## Invalid Data
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Invalid distance | miles = 1.0m | Error Message | "Invalid Number" | Works as expected |
| 02 | Invalid unit | choice = 55 | Error Message | "The number must be between 1 - 3" | Works as expected |
| 03 | Invalid number | choice = "miles" | Error Message | "Invalid Number" | Works as expected |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. One limit is the app closes after one conversion
2. Add a loop so the app doesn't close after one conversion
3. The app only works in Visual Studios 
4. add bootstrap to make the app work on mobile/tablet/desktop 
5. add more units to the list for example centimeters  
