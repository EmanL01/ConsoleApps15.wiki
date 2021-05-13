# App04: Social Network - Inheritance
## Description
This application is the first version of a system that will allow users to post messages and photos that other users can view and like. (Any similarities to Facebook is purely coincidental!).  This App is based on the BlueJ book chapter 8 in version 5, there is no video of that chapter.  In BlueJ version 6 it is discussed in chapters 10 and 11.  

[There is a video to guide you through the code refactoring.](https://youtu.be/5zQTaEsYHoE)     
Please read the BlueJ book for a deeper understanding of the concepts covered.
## Web Only Version
If you wish to create a Web version of this app using ASP.NET Core then YOU MUST WATCH      
[Video: Implement App04 with Inheritance and ASP.NET MVC with EF Core](https://youtu.be/FfzFPZVCY8E) and  a second video in Week 8 Pre-Lesson Videos.

You can if you wish create a web only version (NO CONSOLE APP) which would also count as your extension of the requirements worth around 15% of the marks.  The **Post**, **PhotoPost** and  **MessagePost** classes would form the **Model**, the **Controllers** and **Views** would form the NetworkApp and the **NewsPost** classes. 

You must add any images to an **images** folder (the hmtl naming convention folder names start with lower case letters) inside of the wwwroot folder.  There is no need to add code for users to upload image files.  Although that is an extension that would be needed for a full featured application.
## Features
The user can:-
1. Add a message Post to the list of posts.
2. Add a photo or image Post to the list of posts.
3. Display all the posts with their comments and likes
4. Display all the posts for a date/time period (will have to be minutes in the console app)
5. Display all the posts of a particular author
6. Remove a particular post.
7. Add comments to a particular post.
8. Like and unlike a particular post.
## Design
### UML: Use Case Diagram (16 marks)
![Case Diagram](https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/App04%20Use%20Case%20Diagram.JPG)
### UML: Class Diagram (14 marks)
![Class Diagram](https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/UML%20Diagram%20App04.JPG)
## Testing (18 marks)
![Add Message](https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/Add%20Msg.JPG)

![Add Photo](https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/Add%20Img.JPG)

![Add & Display Like](https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/Like%20Post.JPG)

![Add & Display comment](https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/Comment%20post.JPG)

![Display Date & Time comment](https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/Display%20Date%26Time.JPG)

![Display One UserPost](https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/Display%201%20User.JPG)

![Remove Post](https://github.com/EmanL01/ConsoleApps15/blob/master/ConsoleAppProject/Images/Remove%20Post.JPG)



### Black Box Testing
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Add Message | Hello World | Message added successfully | The message is added successfully | good |
| 02 | Add Photo | Cat.jpg | Photo added successfully | The photo is added successfully | good |
| 03 | Add Like | 1 | Specific Post is chosen and Liked | Post is displayed with the like | Good |
| 04 | Add Comment | 3 | Specific Post is chosen and Commented on | Post is displayed with the comment | Good |
| 05 | Unlike | | 6 | Specific Post is chosen and unlike | If previously liked, like is removed or no changes | The post is displayed with no like |Good|
| 06 | Display all the posts for a date/time period | 3,4 | Time elapsed and date should be shown | Time elapsed and date is shown | Good |
| 07 | Display all the posts of a particular author | 3 | Asks for username and their posts should be shown | Specific username posts is shown | Good |
| 08 | Remove a particular post | 5 | Asks for username and their posts should be removed | Specific username posts is removed | Good |
| 09 | Quit Choice | 7 | The program should end and Closes off | The program should end and Closes off | Good |
## Evaluation (20 Marks)
*The student should add five limitations or useful extensions that could be added to the application*
1. Improvement, Extension or limitation
2. Improvement, Extension or limitation
3. Improvement, Extension or limitation
4. Improvement, Extension or limitation
5. Improvement, Extension or limitation