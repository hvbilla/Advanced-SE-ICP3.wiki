Welcome to the Advanced-SE-ICP2 wiki!

AIM: To Build Weather Application 

# Weather Application

This Application consists of two parts:
1. Weather Component(it also consists of forecasting)
2. Weather-service script


We developed the Weather application based on the AngularJS 7 framework. We made use of the MVC framework that AngularJS offers. We have created the weather-details components ,weather service and asserts are the major components. 

![](https://github.com/hvbilla/Advanced-SE-ICP2/blob/master/Documentation/Untitled%204.png)


**Weather service**: This service makes use of the Openweather API that will make an API request based on the city that is entered. The API request is done based on the API key ID that need to be sent to the backend. We made use of http.get() method to get the values from the backend,


![](https://github.com/hvbilla/Advanced-SE-ICP2/blob/master/Documentation/Untitled%206.png)

**Weather-details component**: This component will make use of various get functions to gather the parsed data from the weather service. The weather forecast function will populate the UI with the parsed information.

 ![](https://github.com/hvbilla/Advanced-SE-ICP2/blob/master/Documentation/Untitled%203.png)

Here, we are getting the data for the API and populating them on the UI using the Weather Detail component.We can see the UI as below :

## Output Data:

**Example 1:**

![](https://github.com/hvbilla/Advanced-SE-ICP2/blob/master/Documentation/Untitled%205.png)

**Example 2:**

![](https://github.com/hvbilla/Advanced-SE-ICP2/blob/master/Documentation/Untitled%201.png)
 







