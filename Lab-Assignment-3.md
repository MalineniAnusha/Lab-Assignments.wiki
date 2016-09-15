#Lab Assignment-3

***
   Name: **Anusha Malineni**     ;                                                       	        Course: **ASE**;
Student ID: **16233382**;                                                                    Lab No: **3**;
Class ID: **27**               ;                                                                  	Date: **14th September,2016**

***

**Objective :**

The main objective of this assignment is to provide an idea to integrate social signin like facebook or google-plus or twitter using OAuth. This is helpful because most of the websites in real world are using information from social websites rather than asking user to give complete details about them. It also demonstrates how to integrate two different API's in a single page. For this application Speech-to-text API is used to capture a speech and convert it to text form and also Alchemy API is used to dram sentiment analysis of the text which is retrieved after converting from speech recorded by user.

**TASK :**

1. Create Login to your application using Social login by using any of the OAuth 2.0
Service from Social Networking Service Providers like (Facebook, Google, LinkedIn,
Yahoo, Twitter, Instagram, etc.)

2. Create a Mashup application using at least Two Web Services (refer to the web services
from the following link). One of them should be from the list of knowledge services.

3. Code validation using JSLint.

Below are the screenshots which describe about the given tasks:

On launching the application, user can see a login page where they can use their credentials to login into the application or can even use facebook or google-plus to signup or signin.

![login_page](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/1.png)

When clicked on facebook button, it asks user to enter their facebook credentials inorder to authorise the app.

![fb_credentials](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/3.png)

After entering the details and clicking on "Log In" button, it asks for user to allow permission to access public data of user.

![access_fb](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/4.png)


This is one way to login into the application, user can also use google-plus which also looks similar to facebook.

![google](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/2.png)


After successful logging with either facebook or google, user is navigated to the home page which looks like below

![homepage](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/5.png)

Here user should click on the microphone button to start recording the speech, after clicking the button if the user is not recording anything, then an alert is displayed asking user to speak something.

![No_speech](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/6.png)

After clicking on microphone button, user can start recording their speech. Text in yellow color indicates that text is recorded but not analysed. This analysation is done using Speech-to-text API.

![recorded_text](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/7.png)

Waiting for some nano seconds we can observe that yellow color is changed to black which means text is now analysed.

![analysing_text](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/8.png)

After the text color is changed to black color, then user can find the sentiment of the recorded speech. The analysis of the sentiment is given in tabular format. This analysation is done with the help of Alchemy API.

![sentiment](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/9.png)

**Validation with JSLint:**

Below are the screenshots which represent JSLint validation

![jslint](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/10.png)

![jslint_report](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/11.png)

![jslint_property](https://github.com/MalineniAnusha/Lab-Assignments/blob/master/Lab-Assignment-3/Documentation/12.png)

**References:**

1) http://www.alchemyapi.com/?gclid=Cj0KEQiArou2BRDcoN_c6NDI3oMBEiQANeix5ghA6Y9wUJE5acxz_84bya4HW3jGXpzk5Z71pJGg_oUaAsa88P8HAQ#utm_source=google&utm_medium=cpc&utm_term=alchemyapi&utm_content=branded-b&utm_campaign=alchemyapi

2) http://mycaption.com/resources/api

3) http://www.jslint.com




