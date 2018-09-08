# ICP - 2 Display Nutrition info using AngularJs, Nutritionix API, IBM Watson API and Twiter bootstrap.

**Name :** Murali Krishna Sai Chukka.

**Class Id :** 9

**Partner Name :** Rupesh Sai Ram Doddala.

**Partner Class Id :** 10

**Partner Wiki URL :** https://github.com/RupeshDoddala/CS5551_4-1_ICP/wiki/ICP_3_Mashupsite

## Objective :  

To use multiple API's in a single page application. Here we used  Nutritionix API and IBM Watson API at the same time. Nutritionix API to get nutrition information of the entered food item. IBM Watson API to speak the results.

## Approach : 

As we are doing single page application using Angular JS, we need a controller. I created Report controller which will contain one methods getNutritionInfo() which will make a get call to Nutritionix API and get the Nutrition info. Once we get the nutrition info I format the out and update the source to audio tag. Then I play the audio. 

## Demo : 

https://www.youtube.com/watch?v=reMJ1Z7Rlzw

## Source code : 

https://github.com/chkrish9/CS5551_Team_4-1_ICP/tree/master/ICP-3/code

## Screenshots :

**1. Home page :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-3/documentation/screen-1.PNG "Home page")

**2. Home page with Result :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-3/documentation/screen-2.PNG "Home page with result")

**3. Mobile Home page :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-3/documentation/Mobile-screen-1.PNG "Mobile Home page")

**4. Mobile Home page with Result :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-3/documentation/Mobile-screen-2.PNG "Mobile Home page with result")

**5. Tablet Home page :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-3/documentation/Tablet-screen-1.PNG "Tablet Home page")

**6. Tablet Home page with Result :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-3/documentation/Tablet-screen-2.PNG "Tablet Home page with result")

## Code Explanation :

**Js code :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-3/documentation/js-code-block.PNG "Js Code")

In the above js code, I make a http.get request to Nutritionix API and get the response. Once we got the response I fetch the **"nf_serving_weight_grams"** and **"nf_calories"**. Then I format a string with two properties, after that I updated the source of the audio tag and play the audio. 
 

**Html code :**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-3/documentation/html-code-block.PNG "HTML Code")

In the above HTML, Create a Header with class "display-4" and then I created the inputgroup (Combining Input and Button) and name the button as Speak. On click of the button I'm calling  getNutritionInfo() method. In the below, I'm displaying the results of serving and calories info of the food item entered. At the same time the audio will play.

***

<div style="text-align:center">### Thank you</div>  

