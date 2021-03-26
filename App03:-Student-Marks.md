# App03: Student Marks
## Description
The first version of this application will allow a tutor to enter a single mark of each of a list of students and it will convert that mark into a grade.  The application will then be able to calculate simple statistics and also calculate and display a student grade profile.
### Features
1. Output and display an application heading
2. Input a single mark for each of at least 10 students
3. Display a list of the students together with their mark and their grade
3. Calculate and display the mean mark, the minimum mark and the maximum mark
4. Calculate and display a grade profile (the percentage of students obtaining each grade)     
5. A Mobile phone version of the App which can save, open and edit the student and their marks

[This is a key tutorial illustrating how to create an SQL Database from C# classes based on Contoso University](https://docs.microsoft.com/en-gb/aspnet/core/data/ef-mvc/intro?view=aspnetcore-5.0)     

[You can add a Google Chart to the Web Version](https://github.com/BNU-CO453/ConsoleApps15/wiki/Adding-Google-Charts)
![Google Pie Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03%20Pie%20Chart.jpg)

| Mark Range | Grade | Classification |
| :----: | :----: | ---- |
| 70-100 | A | First Class |
| 60-69 | B | Upper Second Class |
| 50-59 | C | Lower Second Class |
| 40-49 | D | Third Class |
| 0-39 | F | Fail |
## Design
### UML: Use Case Diagram (12 Marks)

My Case Diagram:
(https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/UML%20Case%20Diagram.JPG)

### UML: Class Diagram (16 Marks)

My Class Diagram:
(https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/App03_Diagram.JPG)


## Testing
### Example Screen Shots (36 Marks)

Output and display an application heading:
(https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/Application%20heading.JPG)

Input a single mark for each of at least 10 students:
(https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/Input%20Marks.JPG)

Display a list of the students together with their mark and their grade:(https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/Display%20Students%2C%20Marks%20and%20Grades.JPG)

Calculate and display the mean mark, the minimum mark and the maximum mark
(https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/Display%20Min%2CMax%20and%20Mean%20Mark.JPG)

The Whole Program:
(https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/Final%20App03.JPG)


### Results of Unit Testing (44 Marks)
*Unit testing screen shot to be inserted by the student*
## Evaluation (20 Marks)

1. Have some sort of validation and error message for e.g. user inputs string or double instead of integer vice versa then the program will display error message and loop until input is in correct format.

2. A method where not only user gets to add their own marks in but also the name of the students as well in contrast to adding marks to already provided names.

3. A method where the program has the option to re-run and the application, with the re-run option the program automatically clears the entered data in the arraylist and after runs the program again from the beginning.

4. Since it's an input of mark then it is fair to say sometimes it is not a whole integer but can come in form of decimals so in this case I could improve it by having the program accept both integer and double input. 


5. Have a method where it allows the user to see a specific student details instead of displaying all students details or enter a mark and whoever marks is within the inputted mark's range then corresponding students details is displayed.