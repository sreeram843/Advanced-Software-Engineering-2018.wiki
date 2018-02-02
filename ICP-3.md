Member 1 
Name: Mentey,Satya Venkata Ranga Janaki Sriram 
Class id: 20

Member 2 
Name: Chithari Amaravathi, Rajiv Varma 
Class id: 4

Wiki link: https://github.com/varma1096/ASE-/wiki/ICP3


ICP team ID: 6-1

**The Summary of the ICP 3 is:**

1.Create your own necessary keys (Edamam and IBM Watson text to speech API’s) to complete assignment 

2.Makean application using *url-1 to display following info:Calories and Total Weight 

3.and also use Watson Text to speech api using url-2 to speak out the searched keyword

## ScreenShots and Explanations: ##

## Software Used: ##

AngularJS is what HTML would have been, had it been designed for building web-apps. Declarative templates with data-binding, MVW, MVVM, MVC, dependency injection and great testability story all implemented with pure client-side JavaScript!

### Edamam API: ###
The Edamam Recipe Search and Diet API lets you integrate recipes and the faceted recipe also count the calories search into your websites or mobile applications. They search algorithm returns the most relevant recipes from the most popular and best recipes along with the calorie count from sources on the web.

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/ICP3/Documentation/EDamam.png)

### IBM Watson Speech API's: ###
The IBM® Text to Speech service provides an API that uses IBM's speech-synthesis capabilities to synthesize text into natural-sounding speech in a variety of languages, dialects, and voices. The service supports at least one male or female voice, sometimes both, for each language. 

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/ICP3/Documentation/Watson.png)

We've implemented this assignment in Angular JS as the code snippet shows below.Using the Edamam's API , we retrieved the number of calories by entering the amount of quantity of food.We get the details in number of calories and weight.

We make a couple of API requests using our created username and password as shown in the below code snippet. One request is to obtain the calories and weight of the entered quantity of food.And the other using the Watson's platform to convert the obtained result to speech.

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/ICP3/Documentation/Code%201.png)

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/ICP3/Documentation/Code%202.png)

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/ICP3/Documentation/Code%203.png)

Application with Calorie Count and Text to speech of the Input are as follows
![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/ICP3/Documentation/Application.png)

![](https://github.com/sreeram843/Advanced-Software-Engineering-2018/blob/master/ICP3/Documentation/Application%202.png)

References:
https://www.ibm.com/watson/developercloud/text-to-speech/api/v1/+&cd=2&hl=en&ct=clnk&gl=us <br/>
https://market.mashape.com/edamam/recipe-search-and-diet <br/>
https://en.wikipedia.org/wiki/AngularJS <br/>



Link to Source Code:https://github.com/sreeram843/Advanced-Software-Engineering-2018/tree/master/ICP3/Source

