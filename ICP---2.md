# ICP - 2 Display Weather report based on selected State and City using AngularJs, Weather API and Twiter bootstrap.

***

**Name :** Murali Krishna Sai Chukka.

**Class Id :** 9

**Partner Name :** Rupesh Sai Ram Doddala.

**Partner Class Id :** 10

**Partner Wiki Documentation URL :** https://github.com/RupeshDoddala/CS5551_4-1_ICP/wiki/ICP_2_WEATHER

***

## Screenshots : 

**1. Initial page**

![Initial Page ](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-2/documentation/screen-1.PNG)

**2. Error message. (When user click show weather button without selecting State and City)**

![Validation message](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-2/documentation/screen-2.PNG)

**3. Error message. (When user click show weather button without selecting City)**

![Validation message](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-2/documentation/screen-3.png)

**4. Updating city dropdown based on selected state.**

![Updating city dropdown based on state selection.](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-2/documentation/screen-4.png)

**5. Displaying results after successful API call.**

![Displaying results](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-2/documentation/screen-6.png)

**6. Mobile Mode (Iphone X)**

![Mobile mode](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-2/documentation/screen-8-mobile-1.PNG)

**7. Tablet Mode (Ipad)**

![Tablet mode](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-2/documentation/screen-8-tablet-1.PNG)

## Code explanation : 

### HTML Code : 

![Html code block](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-2/documentation/code-block-1.PNG)

In the above code, the first div block is used to display error message when the form is not valid. The form include two dropdown menus (one for state and one for city). Initially city dropdown is empty if the state is not selected. Once the state dropdown is selected based on the state city dropdown will populate. The city dropdown will contain only cities which comes under the selected state.

![Html code block](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-2/documentation/code-block-2.PNG)

The above is used for displaying results of weather report for the next 5 hours. In the code **ng-repeat** is used iterate the collection of result. **'|'** is used to filter the data. **limitTo:5** to stop the iteration after the count reaches 5.

### Javascript Code:

![Javascript code block](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-2/documentation/js-code-block-3.PNG)

In the above code, we are declaring and initializing default values to the variables. 

**$scope.statecode = "0"** - Used to set the default value to the State Dropdown.

**$scope.cityname = "0"** -  Used to set the default value to the City Dropdown.

**$scope.errorMsg = false** -  Used to hide the error message when the page load.

![Javascript code block.](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-2/documentation/js-code-block-2.PNG) 

In the above code, **"fillCity"** function is used to populate the cities based on selected state. In the first step, we will get the statecode. Based on the statecode we are filtering the statecity collection and get all cities which are present in that state.

![Javascript code block](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-2/documentation/js-code-block-1.PNG)

In the above code, **displayWeather** function is used to call the Weather API and get the Weather report for next five hours. In the first step, we are getting the selected statecode and city. In the second step, we are passing those statecode and city in the API and making the GET request. Before making the request we are validating the statecode and city. Once the we get the response we are fetching the hourly_forecast from the response and then assign it to $scope.result. This result is used in html template to display the result.


***

## References:

 [USA Cities](https://gist.github.com/Lwdthe1/81818d30d23f012628aac1cdf672627d#file-usacities-js)