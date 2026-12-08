###### **Q1. Files Used in the Notes App**



App.jsx

Home.jsx

index.css

main.jsx

Notes.jsx

Protected.jsx

script.txt

session.jsx

SignIn.jsx

SignUp.jsx

supabaseClient.js

useAuthStore.js

useNotesStore.js

images/image1.jpg



\---



###### **Q2. Need of These Files**



App.jsx :  Shows the main dashboard screen after login.

Home.jsx : Shows the first welcome page of the app.

index.css : Adds colors, fonts, spacing, and design to the app. 

main.jsx : Starts the app and connects all the pages together. 

Notes.jsx : Lets you write, read, edit, and delete your notes. 

Protected.jsx : Acts as a guard so strangers cannot open your notes without logging in. 

script.txt : Holds the setup rules to save notes safely in the online database. 

session.jsx : Remembers that you are logged in, even if you refresh the page.

SignIn.jsx : Gives existing users a form to log into their account. 

SignUp.jsx : Gives new users a form to create a new account. 

supabaseClient.js : Connects our app to the online database (Supabase). 

useAuthStore.js : Handles logging in, signing up, and logging out. 

useNotesStore.js : Saves, loads, edits, and deletes your notes in the background. 

images/image1.jpg :  Background picture to make the app look nice. 



\---



###### **Q3. Description of Content Inside Each File**



1\. App.jsx : Holds the main dashboard screen with the notes area and a Sign Out button.

2\. Home.jsx : Holds the welcome screen, background picture, and buttons for Sign In and Sign Up.

3\. index.css : Holds all styling rules like colors, fonts, buttons, borders, margins, and padding.

4\. main.jsx : Starts the app and sets up page navigation so buttons take you to the right screen.

5\. Notes.jsx : Holds the text boxes and buttons to add, view, edit, and delete notes.

6\. Protected.jsx : Checks if you are logged in; opens the dashboard if yes, or sends you to Sign In if no.

7\. script.txt : Holds setup commands to create the notes storage and block others from seeing your private notes.

8\. session.jsx : Checks and remembers your login status so you stay logged in when you refresh.

9\. SignIn.jsx : Holds the email box, password box, and Login button for returning users.

10\. SignUp.jsx : Holds the email box, password box, and Create Account button for new users.

11\. supabaseClient.js : Holds the web link and secret key that connect the app to the online database.

12\. useAuthStore.js : Stores your user details and handles Create Account, Log In, and Log Out actions.

13\. useNotesStore.js : Holds your notes list and sends updates online whenever you add, change, or delete a note.

14\. images/image1.jpg : The picture file used as the app background.



\---



###### **Q4. Flow of the System**



1\. Start : main.jsx starts the app and gets all pages ready.

2\. Welcome Page :  Home.jsx opens first with options to Sign In or Sign Up.

3\. Enter Details : New users register in SignUp.jsx, while existing users log in through SignIn.jsx.

4\. Verify User : useAuthStore.js checks your email and password through supabaseClient.js.

5\. Save Login : Once approved, session.jsx remembers that you are logged in.

6\. Security Check : Protected.jsx checks your login status and opens the main dashboard (App.jsx).

7\. Manage Notes : Inside Notes.jsx, you can add, view, edit, and delete your notes.

8\. Save Online : useNotesStore.js saves your notes safely, and privacy rules ensure only you can see them.

9\. Sign Out : Clicking Sign Out ends your session and locks the dashboard until you log in again.

