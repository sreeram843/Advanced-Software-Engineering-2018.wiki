**Member 1 Name:** Mentey,Satya Venkata Ranga Janaki Sriram Class id: 20

**Member 2 Name:** Chithari Amaravathi, Rajiv Varma Class id: 4
Wiki link :https://github.com/varma1096/ASE-/wiki/Lab-Assignment-4

**ICP team ID: 6-1**

**The Summary of the Lab Assignment 4 is:**


Create an ionic application having

1.Login and Registration Pages:
The application should have the login page for the existing user and the registration page for new users (You can use part of work done in class Exercise)

2.Homepage
The Page should be Mashup of at least Two Web Services (refer to the web services from the spreadsheet). 
One of them should be from the list of knowledge/Machine learning/AI services and they should be different from the two services you used in your previous Lab assignments. 

3.Testing
Write at least 3-unit test cases related to your application

4.Plugin 
Use at least one Cordova plugin related to your project 

5.Performance:
Use YSlow to analyze the performance of all your pages

6.Deployment:
Deploy the application to your android device/ ionic Lab

7.User Interface:
The application should have good UI/UX.

## Screenshots
Login and Registration Pages for the existing and new user respectively.

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%204/Documentation/Login%20%26%20Signup.png)

Signing in to the interface to upload and analyze image.

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%204/Documentation/Login%201.png)

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%204/Documentation/Signup.png)

Clarifai is an artificial intelligence company that excels in visual recognition, solving real-world problems for businesses.

We select an image and try to predict what kind of an image it is and analyze as well.
The API will return a list of concepts with corresponding probabilities of how likely it is these concepts are contained within the image or video.
![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%204/Documentation/Application.png)

After analyzing the image , the highest probabilities concepts are chosen and an analysis is made based on that.
It then predicts what kind of an image it is and also the  category which it comes under to make accurate predictions.Finally after analyzing the image , it displays the attributes like as female and age 
![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%204/Documentation/Application%201.png)

YSlow is a tool that analyses your page and tells you why it's slow. You can significantly reduce the page loading times and improve the user experience by running the tool and implementing its checklist-style suggestions. It also happens to be a free and open source.
We can see the statistics using Yslow . Our application makes some HTTP requests to the Visual recognition API and results are based on that API.

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%204/Documentation/Yslow%201.png)

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%204/Documentation/YSlow%202.png)

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%204/Documentation/YSlow%203.png)

We tested the application using karma/jasmine . We tested on login and Email validation.

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/Lab%20Assignment%204/Documentation/Test%20cases.png)

Link to Source Code: https://github.com/sreeram843/Advanced-Software-Engineering-2018/tree/master/Lab%20Assignment%204/Source