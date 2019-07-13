### Name: Lakshmana Kumar Mettu
### Class ID: 11

[Mobile@ICP-3 Video Link Here](https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=ddfed29f-49c0-4fdc-a8ad-aa890001d237)

### Introduction:
* This ICP would help you to get insights on how JSON data extracting using API's in android.
* And It will help understand how async class is used in android to handle the errors along with using list view and adapter class .
### Programming elements:
* Android Studio
* Android Emulator
### Objective:
* The main objective of this task are given below.
1. The main activity has to show list of earthquakes using USGS Earthquake API.
2. And when user click on any earthquake info it will redirect to corresponding URL in USGS website.
* It has four Activities.
1. Earthquake.java 
* Defines the required information using get request for location,time,magnitude,and  get request to obtain the URL.
* Code snippets for Earthquake.java is given below.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/ICP'S/ICP-10/Documentation/c1.JPG)

2. EarthquakeActivity.java
* It is used to define the API URL to obtain earthquake list.
* It contains the list view in order to view the earthquake data into list format.
* It has async task to handle the errors while obtaining the json response from URL String.
* It redirects to Queryutils.java to get the required data. 
* It uses the adapter class also.The description for this is given below.
* Corresponding code is shown below.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/ICP'S/ICP-10/Documentation/c2.JPG)

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/ICP'S/ICP-10/Documentation/c3.JPG)

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/ICP'S/ICP-10/Documentation/c4.JPG)

3. EarthquakeAdapter.java
* The main function of Adapter is used to convert the data to list view.
* Here It directs earthquake data to earthquake list.
* Code snippet is shown here.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/ICP'S/ICP-10/Documentation/c5.JPG)

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/ICP'S/ICP-10/Documentation/c6.JPG)

4. Queryutils.java
* It plays a major role in this task.
* Usually It converts the URL String to JSON data using get url request.
* Similarly It will obtain time,location,magnitude for particular earthquake using get json request.
* Code snippets are given below.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/ICP'S/ICP-10/Documentation/c7.JPG) 

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/ICP'S/ICP-10/Documentation/c8.JPG)

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/ICP'S/ICP-10/Documentation/c9.JPG)

* And Accessing internet using manifest.xml file shown below.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/ICP'S/ICP-10/Documentation/c10.JPG)

* Corresponding outputs to show the list of earthquake informatiion and when user click on particular earthquake,fetching the respective url are given below.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/ICP'S/ICP-10/Documentation/o1.JPG)

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/ICP'S/ICP-10/Documentation/o2.JPG)

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/ICP'S/ICP-10/Documentation/o3.JPG)

### Conclusion:
* Hence Using this application learnt how to fetch the json data using API's and also handling errors using async task along with parsing json data.


 

