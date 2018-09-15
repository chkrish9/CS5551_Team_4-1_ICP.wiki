# ICP - 4  Design an Android App with login and translate activity. Use Yandex API to translate the text.

**Name :** Murali Krishna Sai Chukka.

**Class Id :** 9

**Partner Name :** Rupesh Sai Ram Doddala.

**Partner Class Id :** 10

**Partner Wiki URL :** https://github.com/RupeshDoddala/CS5551_4-1_ICP/wiki/ICP_4_Translateapp

## Questions : 

### 1. Differentiate - Linear, Framed, Relative and Constrained layouts?

**Linear Layout:**

Linear layout is single directional which will travel either in the x-axis or y-axis. In Linear layout, the controls placed in either horizontal or vertical. We can set the orientation in LinearLayout tag. 

**Framed Layout:**

Framed Layout is also single directional but this will travel in the z-axis. In Framed layout, the controls placed in one top of other.

**Relative Layout:**

Relative Layout is two directional. A control is placed based on the other control. The control can be placed in any direction (Left, Right, Top and Bottom).

**Constrained Layout:**

Constrained Layout is also two direction. A control can be placed based on constraints which will allow to a position relative to other control.  

### 2. Differentiate implicit and explicit intent?

**Implicit intent:**

The implicit intent is used to communicate between apps.

**Explicit intent:**

The explicit intent is used to communicate between two activities in an app.

### 3. Do the android apps have main()? Justify your answer in either case.

 In Android apps, we have the main activity which will launch when the app starts. We will define an activity as Main activity by specifying  ```<action android:name="android.intent.action.MAIN"/> ``` in **AndroidManifest.xml**. 

## Objective :  

Design an Android App with login and translate activity. Use Yandex API to translate the text.  

## Approach : 

Create two activities, one for login and other for translate. In the login activity place two input fields for username and password. Validate the username and password before going to translate the page. In translate page place an input to take the text from the user and a spinner to show the list of languages. When the user clicks on the translate button make an API call to Yandex for translation. 

## Modules : 

1. Login.

2. Translate. 
       
## Demo : 

https://youtu.be/75bszRedmHo

## Source code : 

https://github.com/chkrish9/CS5551_Team_4-1_ICP/tree/master/ICP-4/code

## Screenshots :

**1. App Icon:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-4/documentation/screenshots/Screen-1.png "App Icon")

**2. Login Page:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-4/documentation/screenshots/Screen-2.png "Login Page")

**3. Login Page with username empty validation message:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-4/documentation/screenshots/Screen-3.png "Login Page")

**4. Login Page with password empty validation message:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-4/documentation/screenshots/Screen-4.png "Login Page with password empty validation message")

**5. Login Page with an invalid username and password error message:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-4/documentation/screenshots/Screen-5.png "Login Page with an invalid username and password")

**6. Translate homepage:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-4/documentation/screenshots/Screen-6.png "Translate homepage")

**7. Translate page with translated text in the Telugu language:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-4/documentation/screenshots/Screen-7.png "Translate page with translated text in the Telugu language")

**8. Translate page with translated text in the Chinese language:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-4/documentation/screenshots/Screen-8.png "Translate page with translated text in the Chinese language")

## Code Explanation:

**1. Login Activity:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-4/documentation/code/1.Login_code_Activity_Xml.PNG "Login Activty")

In Login Activity Design, I used relative layout. I placed the ImageView tag in the top to display the logo of the app. Next, I placed a TextView to display the header Login. After that, I placed two TextViews(Username label and other to display an error message) and one EditText controls(to take input from the user). I repeat the same thing for a password. After that, I placed the Login button.

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-4/documentation/code/1.Login_code_Js.PNG "Login Activty") 

In the Login Activity class, I kept a method called login which will call when the user clicks on the login button. In the Login method, I declared the controls then I took the values from the controls. Before validating the username and password I cleared both the error messages for username and password. After that, I validated the username and password whether there are empty or not. Then, I validate the username and password if the username and password are valid then I redirect to Translate page else displaying the error message.

**2. Translate Activity:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-4/documentation/code/2.Translate%20Act_Activity_Design.PNG "Translate Activty")

In Translate Activity Design, I placed a TextView on the top to display the header. After that, I placed TextView and EditText for user input. Then, I placed a spinner which will load the languages list during runtime. After that placed two more TextView which visibility is set to gone. This TextView will visible when we got the response from the API. Then, I placed two buttons, One to call translate API and other for logout.

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-4/documentation/code/2.Translate_Code_Js_1.PNG "Translate Activty")

The onCreate method is used to initialize the initial setting. In this method, I set up the layout and toolbar. After that, I load the languages by calling loadLangList() method. Then, I got the keys from lang map and convert them to the list to load the items in the ArrayAdapter. This ArrayAdapter I passed to the spinner.

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-4/documentation/code/2.Translate_Code_Js.PNG "Translate Activty")

In the translate method, I got the controls and get the user entered values from that controls. Then I formatted the API URL with respective inputs (Selected language and input text) and make a call to Yandex API. Once I got the response, I convert the response to the JSON object. Then I get the text array. I set the visibility of the TextView to visible and then I displayed the result.

## Conclusion:

In this ICP, I learned about Android flow, different layout in Android and how to call explicit intent from one activity. I also learned how to make an API request from Activity.

***

<h2 align="center">Thank you</h2>  

 


