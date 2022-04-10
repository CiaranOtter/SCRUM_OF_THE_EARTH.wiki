# Architectrue Decomposition
* The user will get the option to sign up or sign into the app, then their details will be saved on the database.
* The user will interact with the tuner and the app will handle the recording function, reading in the pitch and responding with the note being played.
* When the user plays the metronome for any bpm and time signature input, the app will execute the sound.
* When the user uploads a music sheet pdf the app processes it then reads it out.
* The user can request to play a midi file then the app will read the input and release a sound.
* When the user mixes recorded sound and beats the audios will be saved in the database for later retrieval.
* The user can access exercises that will help them with ear training.
* The user can also use the practice tracker which the data will be saved on the database, and they can request to see their progress.

![image](https://user-images.githubusercontent.com/101217071/162644421-ffb8c3ec-122a-42b9-a691-9aa414417f79.png)


## Naming Conventions
We will use simple naming conventions that relate to the use of the features of the app. By making use of the HTML canvas and React.js library, which is a JavaScript library, we will use the provided packages and functions that come along with it to code the features of our app, these include the use of buttons, texts, text editors and so on.

## The Frontend
The frontend section is mostly focused on the look of the app and designing the user interfaces, so the HTML canvas will be of great use here. This section requires creativity but also simplicity so that it makes it easier for the user to navigate the app.

For this project we are taking into consideration the following aspects (when it comes to the look) of the app:

### The Homepage
This is the first thing that the user sees and interacts with. So, the notable feature that would be displayed on this screen is the splash page, which appears when the user opens the app. This page will feature the logo and name of the app. 
After the splash page is shown, the next feature on the screen is the sign-up/sign-in page, this gives the user the option to create a new account or make use of an existing account. This section of the app will make use of a database system, which will store the user’s login info and data.

### The Navigation Bar
The navigation bar includes all the features of the app, in the form of buttons, that the user will interact with, namely: The tuner, the metronome, tools (for the musician to use), a practice feature (where the user can log practice/training sessions and see progress) and the settings. All these features will have an `onClick` function, which will handle the events when the button is clicked.

### The App Features
All the buttons in the navigation bar have an `onClick` function which will open another screen that elaborates more on the app features mentioned above. Graphical user interfaces will be added to every feature, these interfaces include buttons, spinners and so on.

## The Backend
The Backend serves as a response to the button clicks and scrolling done on the app. For the backend, we are going to use the React.js library to code the responses for the frontend features. Every user interface has a response, which will be coded using JavaScript.

### The Homepage
The homepage consists of the sign-in/sign-up page, here when the user adds their information, the backend part will obtain the information from the text editors when the button is clicked and upload it onto the database. The user’s info will be saved in the database for future sign-ins.

### The Navigation Bar and App Features
**1. The Tuner:**

When the user clicks this button, the backend will open a new Activity that takes the user to a new screen with the tuner features. Additionally, the backend will handle the recording function, reading in the pitch and responding with the note being played. We will be reading in the frequencies and comparing them, so the correct note can be outputted.

**2. The Metronome:**
Once again, a new activity is opened, and a graphical user interface is added to resemble a metronome. The backend will handle outputting the metronome activity, that is capturing the time signature and beats per minute (bpm) requirements for the metronome to work.

**3. Tools:**
The tools include extra tools for the user, like chord progression, reading sheet music and so on. The backend will handle allowing the pdf files to be read (for the sheet music), recording sounds and beats, mixing them and returning them to the user.

**4. Practice:**
This log will make use of the database as well. A calendar will be used to help the user keep track of their progress, and this progress will be kept in the database and the backend will return it to the user.


