# ICP - 5  Design an Android App to display the user’s current location with a marker on the map along with coordinate details (lat, lng)

**Name:** Murali Krishna Sai Chukka.

**Class Id:** 9

**Partner Name :** Rupesh Sai Ram Doddala.

**Partner Class Id:** 10

**Partner Wiki URL:** https://github.com/RupeshDoddala/CS5551_4-1_ICP/wiki/ICP_5_Google-maps-location

## Objective :  

To design an Android App to display the user’s current location with a marker on the map along with coordinate details (lat, lng)

## Approach : 

Create one main activity, on the load of the activity check the location permission then load the current location of the user. Once the user enters the location and clicks on Display location info button, move the marker to that location and display latitude and longitude 

## Modules : 

1. Map 
       
## Demo : 

https://youtu.be/Ed7Q1jXoiQE

## Source code : 

https://github.com/chkrish9/CS5551_Team_4-1_ICP/tree/master/ICP-5

## Screenshots :

**1. Asking location permission:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-5/documentation/screen_1.png "")

**2. Displaying the current location of the user:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-5/documentation/screen_2.png "")

**3. On clicking on the marker:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-5/documentation/screen_4.png "")

**4. Displaying the entered location details:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-5/documentation/screen_3.png "")

## Code Explanation:

**1. Checking the permissions:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-5/documentation/code_1.PNG "")

**checkLocationPermission()** method will call on app load. In this method, we will ask the location permission to the user. In this method first, I check the app has permission to **ACCESS_FINE_LOCATION**(To access GPS of the device). If the app has permission to GPS then I'm checking the **ACCESS_COARSE_LOCATION**(Allows an app to access approximate location). If the app doesn't have permission, I'm asking the permission to the user else I'm setting to **mLocationPermission** to true and calling the initMap() method to initialize the map settings. 

**2. Getting the current location:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-5/documentation/code_2.PNG "")

**getCurrentLocation()** will from **onMapReady()** method which will get the current location of the device. First, I'm getting the **FusedLocationProviderClient** from **LocationService** then I'm checking the location permssion. If the app has permission then I'm getting the **lastlocation** of the device from **FusedLocationProviderClient**. After that added the **addOnCompleteListener()** to the location. On Complete I check the task is success or not. If success then I'm updating the location by calling the **updateLocation()** method else I'm logging the eeror.   

**3. Getting the details of the entered location:**

![alt text](https://github.com/chkrish9/CS5551_Team_4-1_ICP/blob/master/ICP-5/documentation/code_3.PNG "")

**getLocationDetails()** will call when the user clicks on the Display location info button. In this, I took the place entered by the user and used **geocoder.getFromLocationName()** to get the location details like latitude and longitude. If location not found then I'm logging the error. Once I get the details I update the marker by calling **updateLocation()** by passing the latitude and longitude from address and zoom 15f. 

## Conclusion:

In this ICP, I learned about google maps, getting the current location and getting the details of the entered location.

***

<h2 align="center">Thank you</h2>  

 


