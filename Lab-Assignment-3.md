**Member 1 Name:** Mentey,Satya Venkata Ranga Janaki Sriram Class id: 20

**Member 2 Name:** Chithari Amaravathi, Rajiv Varma Class id: 4



**ICP team ID: 6-1**

**The Summary of the Lab Assignment 3 is:**

Create android application following the guidelines strictly:

1)Login and registration activities
The application must have a sign-up and login activities. Successful login must take the user to the application main activity.

a)OAuth Login:
As part of login activity implement any of the OAuth 2.0 service provided by the Social Network Service Provider like Facebook, Gmail, Twitter etc. other than the one implemented in Lab 2
Hint: You can use any authentication service from Firebase
2)Home Activity:
Use any Machine Learning API of your choice:[Watson, GoogleML, AWS]

References:
1.https://www.kdnuggets.com/2017/02/machine-learning-data-science-apis-updated.html

3)Storage:  
Use any of Firebase cloud services like Real-time storage etc.

Check this tutorial:https://youtu.be/QETnC6SEwa04

Features:
Use any of the smartphone hardware features like Sensors/Camera/Media/Connectivity/Maps etc.

5)User Interface:
Design UI with good UI practices and transitions from one activity to other

## ScreenShots and Explanations: 
**Firebase Database:**
Firebase provides a real-time database and backend as a service. The service provides application developers an API that allows application data to be synchronized across clients and stored on Firebase's cloud. The company provides client libraries that enable integration with Android, iOS, JavaScript, Java, Objective-C, swift and Node.js applications. The database is also accessible through a REST API and bindings for several JavaScript frameworks such as AngularJS, React, Ember.js and Backbone.js. The REST API uses the Server-Sent Events protocol, which is an API for creating HTTP connections for receiving push notifications from a server. Developers using the real-time database can secure their data by using the company's server-side-enforced security rules.

In this assignment, We used Firebase for the user registration

Oauth with Facebook: With the help of Facebook login, We can login to the application with Facebook username and password. If the user is not having a Facebook account, User can create one.

This is our Home Activity where users are let to register and login. We also provided OAuth Service for the users to be able to login.

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%203/Documentation/Screenshot_20180301-100219.png)


This is our Sign UP Activity , when we tap on the button "Sign up" in the main activity ,it takes us to registration activity. We used the authentication service from the firebase.

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%203/Documentation/Screenshot_20180302-050245.png)

Adding Facebook as one of the login methods in firebase Authentication Console. 
![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%203/Documentation/adding%20fb%20as%20login%20method.png)

It shows that Services are enabled for Facebook and regular Email.
![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%203/Documentation/enabled%20servies.png)
Generated Facebook's APP ID AND APP SECRET KEY to utilize OAuth login.

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%203/Documentation/fb%20keys.png)

Credentials in the firebase for the users to login . Here we've given one user name and password to be able to login.

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%203/Documentation/credentials.png)

Login Activity :
![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%203/Documentation/Screenshot_20180302-051359.png)

Code Snippet for the login activity using Firebase Authentication .
![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%203/Documentation/Screenshot%20(70).png)

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%203/Documentation/Screenshot%20(64).png)

IBM's visual recognition API key :
![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%203/Documentation/IBM%20watson.png)


After we login , we have an option of taking a picture. Since this app uses visual recognition API provided IBM, we get an output as shown in the next screenshot.

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%203/Documentation/WhatsApp%20Image%202018-02-28%20at%2011.26.00%20PM.jpeg)


When taken an image of coffee , it recognizes it as coffee (hot or cold).

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%203/Documentation/Output.PNG)