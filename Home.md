* [Team Details](#Team-Details)
* [Objectives](#Objectives)
* [Features](#Features)
* [Steps](#Steps)
* [Youtube Video](#Youtube-Video)
* [Configuration](#Configuration)
* [Limitations](#Limitations)
* [References](#References)

# Team Details
<table>
    <tr>
        <th>Student</th>
        <th>Email</th>
        <th>Github ID</th>
        <th>Class ID</th>
    </tr>
    <tr>
        <td>Jonathan Wolfe</td>
        <td>jawhf4@mail.umkc.edu</td>
        <td>JAWolfe04</td>
        <td>28</td>
    </tr>
    <tr>
        <td>Bill Yerkes</td>
        <td>wy2n6@mail.umkc.edu</td>
        <td>BillYerkes</td>
        <td>31</td>
    </tr>
</table>

# Objectives
Create a simple ionic application using any of the ionic templates [tabs, sidemenu].
Make changes to the template to display:
1. Login and Registration Activities
    * The application must have a sign up and login activities.

2. A Main page
    * The Page should be Mashup of at least Two Web Services (refer to the web services from the spreadsheet). One of them should be from the list of knowledge/Machine learning/AI services and that you haven’t used in your previous work.

3. Testing
    * Write at least 3-unit test cases related to your application.

Deploy the application to android device/ web/ ionic lab. We were unable to deploy on ionic lab, so instead it was deployed on the Chrome browser and emulated using Chrome Dev Tools.

# Features
* Unique User Login
* Toast displays incorrect email/password pairing
* User Registration
* User registration does not allow duplicate email
* Toast displays duplicate email
* Ability to enter a statement for sentiment analysis
* Display of results from sentiment analysis from [UClassify](https://uclassify.com/)
* Search for a movie on [The Open Movie Database API](http://www.omdbapi.com/)
* Display results of movie search from [The Open Movie Database API](http://www.omdbapi.com/)
* Display movie page from [The Open Movie Database API](http://www.omdbapi.com/)

# Steps

# Youtube Video
[![Video Demonstration](https://img.youtube.com/vi/_QE7thr9jY4/0.jpg)](https://www.youtube.com/watch?v=_QE7thr9jY4)

# Configuration
* Requires npm install to run before the project will work
* Requires npm serve on Server
* App runs with ionic serve

# Limitations
* Login can be bypassed by entering the destination url
* Does not handle api disconnects
* Requires local sqlLite server for login/registration to work
* Does not work offline

# References
1. [Building an Ionic 4 JWT Login with Tab Bar & Angular Routing](https://devdactic.com/ionic-4-jwt-login/)
2. [How to Build Your First Ionic 4 App with API Calls](https://ionicacademy.com/ionic-4-app-api-calls/)
3. [Ionic 5/Angular JWT Authentication Tutorial: Node & Express.js Server](https://www.techiediaries.com/ionic/ionic-5-jwt-authentication-node-expressjs/)