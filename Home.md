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
Files are summarized here rather than adding code as there is too much to post, only a few code snippets are shown. In addition, only files that are not auto-generated are mentioned.

### Server.js
This runs the fake backend for adding users and logging in users.

### user.ts
This file provides the structure for user data.

### app-routing.module.ts
This file handles overall routing between login, registration and member tabs.
```typescript
const routes: Routes = [
  {
    path: 'members',
    loadChildren: () => import('./tabs/tabs.module').then(m => m.TabsPageModule)
  },
  {
    path: '',
    loadChildren: () => import('./login/login.module').then( m => m.LoginPageModule)
  },
  {
    path: 'register',
    loadChildren: () => import('./register/register.module').then( m => m.RegisterPageModule)
  }
];
```

### app.component.spec.ts
This file has two unit tests that were not auto-generated. The first verifies AppComponent was created and the second tests if it has two pages.
```typescript
it('should be created', () => {
    expect(component instanceof AppComponent).toBe(true);
  });

  it('should have two pages', () => {
    expect(component.pages.length).toBe(2);
  });
```

### tabs.page.html
This creates the display of the tabs

### tabs-routing.module.ts
This handles routing between tabs.
```typescript
const routes: Routes = [
  {
    path: '',
    component: TabsPage,
    children: [
      {
        path: 'UClassify',
        children: [
          {
            path: '',
            loadChildren: () =>
              import('../UClassify/UClassify.module').then(m => m.Tab1PageModule)
          }
        ]
      },
      {
        path: 'Movies',
        children: [
          {
            path: '',
            loadChildren: () =>
              import('../Movies/Movies.module').then(m => m.Tab2PageModule)
          }
        ]
      },
      {
        path: 'Movies/:id',
        loadChildren: () => import('../movie-details/movie-details.module').then( m => m.MovieDetailsPageModule)
      },
      {
        path: '',
        redirectTo: 'UClassify',
        pathMatch: 'full'
      }
    ]
  },
  {
    path: '',
    redirectTo: '/members/UClassify',
    pathMatch: 'full'
  }
];
```

### auth-response.ts
This contains the structure for communicating with the server.

### auth.service.ts
This is major controller for handling logins and registration.

### auth.guard.ts
This verifies the login is valid and allowed to enter the members tabs.

## Login
![Login Page](https://github.com/JAWolfe04/CS5551-Lab-4/blob/master/Documentation/Login%20page.png)

### login.page.ts
This file handles collecting info from the login form and logging in to the members tabs.

### login.page.html
This displays the login component.

## Registration
![Registration Page](https://github.com/JAWolfe04/CS5551-Lab-4/blob/master/Documentation/Registration%20page.png)

### register.page.html
This displays the registration forms.

### register.page.ts
This file collects the info from the registration form and sends it to the local server.

## UClassify
![UClassify Page](https://github.com/JAWolfe04/CS5551-Lab-4/blob/master/Documentation/UClassify.png)

### UClassify.page.spec.ts
This file contains the third unit test. It tests if the page title is 'UClassify'.
```typescript
it('should have expected <ion-title> text', () => {
    fixture.detectChanges();
    const title = de.nativeElement;
    expect(title.innerText).toMatch('UClassify',
        '<ion-title> should say "UClassify"');
  });
```

### UClassify.page.html
This file handles the display of the sentiment analysis by UClassify.

## Movie Search
![Movie Search](https://github.com/JAWolfe04/CS5551-Lab-4/blob/master/Documentation/Movie%20search.png)

### movie.service.ts
This handles the movie information between the movie search and movie-details page.

### Movies.page.ts
This file handles movie searches and routing info to the details page.

### Movies.page.html
This file handles the display of the Movies search page and result list.

## Movie Details
![Movie Details](https://github.com/JAWolfe04/CS5551-Lab-4/blob/master/Documentation/Movie%20details.png)

### movie-details.page.ts
This file handles the routing of info from the movies search results and movie details.

### movie-details.page.html
This handles the display of movie details.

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