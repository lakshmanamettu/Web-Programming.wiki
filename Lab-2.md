### Name: Lakshmana Kumar Mettu
### Class ID:11

[Lab-2 Video Link Here](https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=ab477f1f-6eaa-4288-b66e-aa91017ace69)

### Introduction:
* Implementation of user authentication web application.
* Developing an android application using social logins like gmail,facebook etc.
### Programming elements:
* HTML5
* CSS
* Bootstrap
* Java Script
* Java
### Platforms Required:
* Jet brains web storm
* Android Studio
### Connections and API's:
* MongoDB
* Facebook oauth
* Google oauth
### Task-1:
### Objective:
* The main objective of task-1 is to develop mean stack web application.
* User should Register
* User can login into home page using registered details
* User should Save their data
* login status when they are moving to other pages
* Output screen changing depending on the moving pages 
* Logout session by user
* Corresponding Code snippets for this task are given below
### Approaches and Workflow:
* The main component for this task is server.js where user implement url connection to mongoDB which is shown below.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c1.1.JPG)

* Here DB name is library and have created collection as lab-2.
* After establishing the connection user can register their details and for each case pop-up will be shown.
* And also update and delete functionalities are implemented for database shown in code snippet

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c1.2.JPG)

* User will redirect to local host and register and login into pages using saved details.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c1.3.JPG)

* Now app.js having functions for login,register and displaying pop-up messages depending on the user status.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c1.4.JPG)

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c1.5.JPG)

* It has functions for updating the dish details shown below.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c1.6.JPG)

* Moving onto register page where user register their details user name and password.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c1.7.JPG)

* User can login with registered details using login page given below.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c1.8.JPG)

* Home page having item details shown below.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c1.9.JPG)

* Finally profile page is also implemented with user details.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c1.10.JPG)

### Output:
* Connecting to server shown below.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o1.1.JPG)

* Register page

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o1.3.JPG)

* Login page

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o1.2.JPG)

* when user login with  saved details they will re-direct to home page shown below.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o1.4.JPG)

* Details inserting and updating in home page

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o1.5.JPG)

* When user click on next page ,redirects to profile page.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o1.6.JPG)

* Details deletion in database

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o1.7.JPG)

* when user click on logout button ,it will redirect to login page given here.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o1.8.JPG)

* Showing updated details in database

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o1.10.JPG)

* Screenshot to show details are deleted in database

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o1.9.JPG)

### Task-2:
### Objective:
* To design an android application
* It has normal login and signup
* It also has social login like facebook, gmail etc
* It should display the user details like DOB,mail,location etc in the welcome page.
* It has logout button
### Approaches and Workflow:
* Coming to the code part it has two activities.
1. MainActivity.java
2. HomeActivity.java
* Mainactivity has normal login button,user login with their given username and password.
* It also has social logins gmail and facebook oauth.
* Using Json parser facebook details are validated
* And by googleAPI oauth class gmail credentials are validated.
* If user enters wrong user name or password It shows wrong credentials.
* The corresponding code snippets are shown below.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c2.1.JPG) 

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c2.2.JPG)

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c2.3.JPG)

* Validating the credentials

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c2.4.JPG)

* Gmail login implementation

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c2.5.JPG)

* Coming to the Homeactivity,where user details are implemented.
* It also containing logout button
* code snippet for home activity is given below

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c2.6.JPG)

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c2.7.JPG)

* Googleoauth class shown below.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/c2.8.JPG)

### Output:

* Main activity having login ,sign up and social logins Facebook and gmail.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o2.1.JPG)

* Normal login

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o2.2.JPG)

* Welcome screen showing the user details

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o2.3.JPG)

* Gmail login

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o2.4.JPG)

* Redirecting to welcome screen with gmail login

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o2.5.JPG)

* Facebook login 
* Since password attempts are exceeded so it is showing error message otherwise it redirects to welcome page.

![](https://github.com/lakshmanamettu/Web-Programming/blob/master/Lab-2/Documentation/o2.6.JPG)

### Conclusion:
* Hence Mean stack application as per the requirements has been completed
* Also Implementation of android application using social login and signup with normal details has accomplished
* Learnt real time database usage in web as well as in android.






