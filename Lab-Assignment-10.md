## Lab Assignment - 10

***
   Name: **Anusha Malineni**     ;                                                       	        Course: **ASE**;
Student ID: **16233382**;                                                                    Lab No: **10**;
Class ID: **27**               ;                                                                  	Date: **02nd November,2016**

***
**Objective :**

The main aim of this tutorial is to develop REST services for CRUD operation in MongoDB, this REST service is used in web application which contains Admin Login, Student Details, Home page where admin can view list of students and also admin can update/delete details. This application has to be deployed in Amazon AWS.

**Softwares/Tools Used :**

Mongo DB, Amazon AWS, WebStorm, HTML, NodeJS, CSS

**Application Desciption :**

This application is mainly to perform CRUD operations in Mongo DB with REST Service. Application contains Login page where the Admin has to login with valid details. After login list of students are fetched from Mongo DB and displayed on Home Screen. Admin can also add new student details. Apart from this admin can update the student details and can delete the existing student. This application is deployed in Amazon AWS with below WAR file .

RAR FILE : https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Source/Lab-Assignment-10.rar

Once the application is deployed successfully in AWS a link is generated. Through which any one can access to the application.

![upload](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/15.png)

![Amazon_Deployment](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/16.png)

Once the link is access the user can see login page, where the admin has to login with valid email id and password as shown below. If the user has not entered any details then validation will thrown to user.

**ADMIN LOGIN SCREEN**

![Login_page](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/1.png)

**LOGIN PAGE WITH VALID DETAILS**

![login_details](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/2.png)

Once the admin is logged in successfully, the admin can view student details which are fetched from MongoDB. So initially the connection is made to MongoDB by specifying the respective Collection Name. (Mongo URL: mongodb://Anusha:Anusha@ds035613.mlab.com:35613/grocery_database). If there are no details then null values are displayed in Home screen.

**INITIAL DATABASE SETUP**

![No_details](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/3.png)

To add student details, admin has to successfully login to the application. Here the admin has to enter student details and once submits the form the details are stored in Mongo DB and the same is displayed in Home screen

**REGISTER STUDENT DETAILS HERE**

![registration](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/4.png)

**DETAILS STORED IN MONGODB**

![MONGO](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/5.png)

**ADDING ANOTHER STUDENT DETAILS**

![stu](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/6.png)

**MONGODB WHEN TWO STUDENT DETAILS ARE ADDED**

![TWO](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/7.png)

**HOME SCREEN WHEN CLICKED ON VIEW DETAILS**

![HOME](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/8.png)

**HOME SCREEN AFTER ADDING FEW STUDENT DETAILS**

![FEW](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/9.png)

Admin can also delete the student from the Home screen, the deleted student is also removed from Mongo DB and the user is not displayed in Home screen.

**STUDENT ID IS GIVEN TO DELETE**

![DELETE](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/12.png)

**ON SUCCESSFUL DELETION, SCREEN IS REDIRECTED TO**

![SUCCESS](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/13.png)

**UPDATED STUDENT LIST AFTER DELETION**

![DELETE_SUCCESS](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/14.png)

Apart from adding new students, admin can update the student details too. The updated details will be stored in Mongo DB and the same in displayed in Home Screen also.

**UPDATE STUDENT DETAILS HERE**

![UPDATE](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/17.png)

**ON SUCCESSFUL UPDATE SCREEN IS REDIRECTED TO**

![UPDATE_SUCCESS](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/10.png)

**UPDATED STUDENT DETAILS ARE REFLECTED ON THE HOME SCREEN**

![UPDATED_DETAILS](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-10/Documentation/11.png)

**REFERENCES**:

1) http://stackoverflow.com

2) https://mlab.com

3) https://aws.amazon.com/


