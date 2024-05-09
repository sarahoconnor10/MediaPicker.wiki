## What is MediaPicker?
_*MediaPicker is best used as a Mobile App!_
_*To use run this app, you must install @capacitor/keyboard, @capacitor/geolocation, and @ionic/storage-angular_

MediaPicker is an app designed to allow users to find movies to watch.

At a glance, MediaPicker allows the user to create an account, log in, save their details, search for movies, and generate random movies.

## Pages 
### Home Page
![image](https://github.com/sarahoconnor10/MediaPicker/assets/128639573/d5806ac7-396a-418e-9ff6-73bce4726f5b)

The Home Page consists of a button to go to the profile section of the page, a button to find a movie, and a list of current popular movies.

If you are logged in, you will be greeted at the top of the page.

Upon clicking the Profile icon, if you're not already logged in, you're brought to the Log In Page.

### Login Page
![image](https://github.com/sarahoconnor10/MediaPicker/assets/128639573/ed318b51-4b1b-4858-b4e0-29d6dd040d32)

In the Login Page, you can either input your existing username and password, if you have an account, or you can go to the Register Page by clicking the 'Here' in 'Register Here'.

If you do already have an account, you can input your username and password, and click log in.
Once logged in, you now have access to your Account Centre, which you can go to by clicking the Profile icon on the Home Page.

### Register Page

![image](https://github.com/sarahoconnor10/MediaPicker/assets/128639573/9211ba4d-98de-4bec-a196-d127b6a38cc5)

The Register Page allows you to input various details about yourself to be saved to your account. These details include name, email, a unique username, and a password. The password must contain a numerical value, and must be at least 6 characters long.

Once you click 'Create Account' and your details are validated, your account has been created, and you are brought back to the Log In page to enter your credentials.

### Account Centre Page

![image](https://github.com/sarahoconnor10/MediaPicker/assets/128639573/2d6ed62a-2c35-40fa-80a0-068cb83dfaf5)

The Account Centre is your hub for everything related to your account. 
If you allow the app to have access to your location, the time and date will be displayed in the top right corner.

You will also see account details such as name, email, username, and location.

You also have the option to change your password. 
To do this, you must enter your existing password and the new password in their respective input fields, and click 'Confirm'.
If your old password is correct, and your new password is valid, your password will be changed. You will not be automatically logged out.

At the bottom of this page there are two other options - Log out, and Delete Account.

Upon clicking 'Log Out', you are simply logged out of your account and brought back to the Home Page.

![image](https://github.com/sarahoconnor10/MediaPicker/assets/128639573/89c25466-3654-4b2f-802c-c4cbb0b23952)

Upon clicking 'Delete Account', you must confirm you are sure, and your account is deleted once confirmed.

Once your account is deleted, you're brought back to the Home Page.

## Movie Pages
![image](https://github.com/sarahoconnor10/MediaPicker/assets/128639573/c4e39e11-5ab8-4598-8bae-6e634485a892)

Once clicking the "Find a Movie" button on the Home Page, you're brought to the first movie page.

This page has two buttons, one opens a page to search for a specific movie, and the other opens a page to generate a random movie.

### Search for a Movie
![image](https://github.com/sarahoconnor10/MediaPicker/assets/128639573/9cc2157a-6b35-4101-8bbe-315b4a613e8b)

The Search page consists of a search bar at the top, in which you use to input your search term. 

_*Keyboard plugin available if you are using mobile device_

Once you click the search icon, the results will be displayed below the search bar. You can scroll through these, there may be many results.

When you're finished with the Search Page, you can click the 'Close' in the top right, and be brought back to the main Movies Page.

### Random Movie Generator
![image](https://github.com/sarahoconnor10/MediaPicker/assets/128639573/d199d5cb-c4d5-4a6c-becc-fede53484032)

The Random Movie Page initally only consists of a button, which once clicked, generates a random movie and displays it to the screen.

![image](https://github.com/sarahoconnor10/MediaPicker/assets/128639573/ac5ceffd-b2ea-4e6e-b629-d08a09171d92)

