# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
3. Calculate and display the mean mark, the minimum mark, and the maximum mark
4. Calculate and display a grade profile (the percentage of students obtaining each grade)     
5. A Mobile phone version of the App which can save, open and edit the student and their marks  

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram (12 Marks)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App%2003%20Use%20Case%20Diagram%20.jpg)

### UML: Class Diagram (16 Marks)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App%2003%20Class%20Diagram.jpg)

## Testing
### Example Screen Shots (36 Marks)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App%2003%20screenshot%20part%201.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App%2003%20screenshot%20part%202.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App%2003%20WebUI%20Part%201.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App%2003%20WebUI%20Part%202.JPG)

### Results of Unit Testing (44 Marks)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App%2003%20Unit%20Test.JPG)

| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Enter 0 as Tyronne| mark = 0 | Mark for Tyronne = 0 | Works as expected |  |
| 02 | Enter 50 as Roche | mark = 50 | Mark for Roche = 50 | Works as expected |  |
| 03 | Enter 100 as Saki | mark = 100 | Mark for Saki = 100 | Works as expected |  |
| 04 | Invalid Mark (< 0) | mark = -1 | Error Message | Works as expected |  |
| 05 | Invalid Mark (> 100) | mark = 150| Error Message | Works as expected |  |
| 06 | Invalid Mark (non-integer) | mark = 90% | Error Message | Works as expected |  |
| 07 | Add 10 Students | Added using web app | Stored in database | Works as expected |  |
| 08 | Edit Student | name = Tyronne -> Tyronne Bradurn <br>mark = 50 -> 100 | name = Tyronne Bradburn <br>mark = 100| Works as expected |  

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App%2003%20Screenshot%20part%203.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App%2003%20WebUI%20Part%203.1%20.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App%2003%20WebUI%20Part%203.2%20.JPG)

![](https://github.com/Tyronne282/-BNU-CO453-ConsoleApps-1-5-Tyronne/blob/master/ConsoleAppProject/Images/App%2003%20WebUI%20Part%203.3%20.JPG)

## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Assign a course to each student as students will be on different courses 
2. Display the grade alongside the mark 
3. Add the middle/last name column 
4. Add a piechart for visual representation
5. Add a drop-down menu to add courses and marks