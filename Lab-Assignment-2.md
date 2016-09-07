## Lab Assignment - 2

***
   Name: **Anusha Malineni**     ;                                                       	        Course: **ASE**;
Student ID: **16233382**;                                                                    Lab No: **2**;
Class ID: **27**               ;                                                                  	Date: **07th September,2016**

***
**Objective :**

The main objective of this assignment is to provide an idea of how to create static and dynamic web pages using HTML, CSS and also JavaScript. This assignment has the basic web pages used for login, registration and after successful login a mapview is loaded where user can enter names of any two places to find distance between them and also to get weather details about those places. When first letter of the place is given in textfield, automatic suggestions pops related to entered alphabet.

**TASK :**

Create Wireframes and a web application with at least 3 pages: Login: Create 2 buttons login, register. On clicking register button, page needs to transition to register page. On clicking login, it navigates to home page. 
 
Register: Should have a form to take basic information from the user. 
 
Home: Home page should use external web service to mark Start and End Points using Google Map Web Services and also display the weather details for both the places. Location should autocomplete feature for input.


Below are the wireframes which describe about home, login, register and mapview

![Home_Page](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/Launching_Page_Wireframe.png)

This is the first page when we open the application. A new user can user register to get access of the map or a registered user can use login directly

![Login_Wireframe](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/Login_Page_Wireframe.png)


This is the login page where user enters the registered email and password to log in to the next page

![Register_Wireframe](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/Registration_Page_Wireframe.png)

This is the registration page for a new user where user enters basic information


![Map_Wireframe](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/MapView_Wireframe.png)

After successful login, a user is navigated to the map view to get route between two places

**Screenshots of Web pages**

![Login_Page](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/Login_Page.png)

This is the actual implementation of home page

![Register_Page](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/Register_Page.png)

This page is the actual implementation for registering a new user. No field should be left empty also both password and confirm password must match in order to register successfully.

We can see this in below screenshot

![Register_details](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/Register_Page_Credentials.png)

After this, user is directed to login page.

![Login](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/Login_Page.png)

Here user have to give the registered mail and password used for registration. Only then user is validated and moved to next page.

![Login_Credentials](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/Login_Page_Credentials.png)

Once the user is validated, page is navigated to map view

![Map_View](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/First_Page.png)

User should give input text to source and destination fields in order to get route between the two. Also weather report at both places are displayed at the top right corner of the page. Location autocompletes when first alphabet is given.

![California](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/First_Page_California.png)

![NewYork](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/First_Page_NewYork.png)

![Distance](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-2/Documentation/final_page.png)

When user fills the two textfields and clicks on get directions button, then route between two places is calculated and weather is displayed on the card. Local storage is used to store all user details in order to validate for registered user.


**References :**
1) http://www.w3schools.com/html/html_basic.asp
2) https://creately.com/app/
3) http://www.tutorialspoint.com/html/html_basic_tags.htm


