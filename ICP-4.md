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

Relative Layout is two directional. A control is placed based on that the other controls are placed. The control can be placed in any direction (Left, Right, Top and Bottom).

**Constrained Layout:**

Constrained Layout is also two direction. A control can be placed based on constraints which will allow to a position relative to other control.  

### 2. Differentiate implicit and explicit intent?

**Implicit intent:**

The implicit intent is used to communicate between apps.

**Explicit intent:**

The explicit intent is used to communicate between two activities in an app.

### 3. Do the android apps have main()? Justify your answer in either case.

 In Android apps, we have the main activity which will launch when the app starts. We will define an activity as Main activity by specifying  **<action android:name="android.intent.action.MAIN" />** in **AndroidManifest.xml**. 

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




