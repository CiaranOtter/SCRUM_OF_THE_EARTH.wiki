# Logical View
## Class Description
## Metronome and Tuner

The Metronome and Tuner classes make use of objects and classes provided by the pitchFinder, react-native-recording and react-native-sound to record,  play and detect the pitch of sound the user plays to or from the app. 

### Tuner

The Tuner class consists of attributes:
* `refereneceNote` - an integer value representing the middle A note as a point of reference in order to interpolate an integer-based scale to classify notes.
* `Semitone` - an integer value representing the difference on the interpolated scale that represents one musical semitone.
* `NoteName` - a list of string values that classify the name of the notes being used to map to the scale.

and contains the following methods:
* `start()` - which takes in no parameters and initialises the use of recording and the microphone, starts listening for sounds and sets a handler for in income of recorded data.
* `getStandardFrequency` - which takes in an integer value representing a note on the interpolated scale. It returns the calculated frequency of that note with reference to the refernceNote.
* `getCents()` - which takes in a floating point value representing frequency and an integer value representing a note that we are tuning to. it returns the accuracy of a frequency to the tuning note in musical cents.

#### Manual Tuner
The manual tuner is a subclass of tuner and should be used when the user wants to tune by their own ear rather than by microphone.

the manual tuner contains the attributes:
* `playableNotes` - which represents a list of notes that have corresponding sound files that can be played back to the user.

and contains the methods to play these sound files individually when needed.

#### Automatic Tuner

the automatic tuner is a subclass of the tuner class and should be used when the user wants to tune to a specific string. e.g when tuning to a certain string on a guitar-based on standard tuning.

the automatic tuner contains the attributes:
* `TargetNote` - which is an integer value representing the desired note to be tuned to.

and contains the methods of:
* `getCents()` - which is an overridden method for finding the value for the accuracy of the recorded frequency to the target Note in cents.

#### Chromatic Tuner

the chromatic tuner is a sub-class of the tuner and should be used when the user whats to fine-tune a note in the chromatic scale (A, A#, B, C, C#, D, D#, E, F, F#, G, G#). 

The chromatic tuner contains the attributes:
* **state** - which contains the state of the name (string), octave (integer) and frequency (float) of a recorded note.

and it contains the methods of:
* `update()` - which updates the state of the tuner.
* `componentDidMount()` - an overridden method that will request permission to record when the app has started.

## Class Diagram
![](https://github.com/CiaranOtter/SCRUM_OF_THE_EARTH/blob/main/wiki_images/tuner_class_diagrams.png)

### User Class

The user object contains three attributes: `userID`, `password`, and `scheduleReference`, which will be stored in a SQL database. The User Class is linked to the Schedule Class on `scheduleReference` attribute.

**Schedule Class**

A user, provided they have a valid `userID`, can keep track of their practice schedule through the use of a Schedule object. Each Schedule object has the attributes, `taskName`, `startTime`, and `endTime`. A user is able to add, remove and edit objects in this class.

**Exercise**

An Exercise object has the attributes question, answer, and score. 

### State Diagram
![](https://github.com/CiaranOtter/SCRUM_OF_THE_EARTH/blob/main/wiki_images/Musician%20State%20Diagram.png)

### State Diagram (Beat Maker)
<img src="https://github.com/CiaranOtter/SCRUM_OF_THE_EARTH/blob/main/wiki_images/Beat%20Maker%20State%20Diagram.png" width="625" height="550">


# Development View

The app contains three interfaces:
* the `Metronome` interface - that is used to contain the metronome to keep time while playing music.
* the `Tuner` interface - that is used to contain the tuning functionalities of the app and contains the `manual, `automatic` and `chromatic` components.
* the `tools` interface - where the additional tools for the app such as the `pdf reader`, the `beat maker` and chord `progressions maker` are contained.
* the `settings` interface - which allows the user to change specifications and settings for the app in order to personalise the experience
* the `practice` interface - where the user will log their practice and notes while using the app.


### Component Diagram
![](https://github.com/CiaranOtter/SCRUM_OF_THE_EARTH/blob/main/wiki_images/Musician%20Component%20Diagram.png)

### Component Diagram (Beat Maker)
<img src="https://github.com/CiaranOtter/SCRUM_OF_THE_EARTH/blob/main/wiki_images/Beat%20Maker%20Component%20Diagram.png" width="700" height="500">


# Process View
The user will sign in to the system in order to gain access. The user will then be able to select which interface on the app they would like to use. The tuner, the metronome, the tools the settings or the practice log.

In the case that they select the tuner, they can then play a sound to the app. The app will then find the dominant frequency and the pitch of that frequency. The app will then calculate the accuracy of the detected pitch to the closest note in the chromatic scale. It will then display an output to the user to indicate whether the note is sharp, flat or in tuner.

in the case that the user selects the metronome:
the user can input the desired tempo, and time signature to the app. The app will then calculate these requirements to set a time interval for the metronome. the user can press the play button. The app will then play a tapping sound every interval on the calculated interval until the user presses the pause button.

### Activity Diagram
![](https://github.com/CiaranOtter/SCRUM_OF_THE_EARTH/blob/main/wiki_images/Musician%20Activity%20Diagram.png)

### Activity Diagram (Beat Maker)
<img src="https://github.com/CiaranOtter/SCRUM_OF_THE_EARTH/blob/main/wiki_images/Beat%20Maker%20Activity%20Diagram.png" width="625" height="800">

### Sequence Diagram
![](https://github.com/CiaranOtter/SCRUM_OF_THE_EARTH/blob/main/wiki_images/Musician%20Sequence%20Diagram.png)

# Physical View
### Deployment Description
User runs Musician App on their device which is supported by Expo Client. Expo runs the JavaScript files—including the React Native library. The server device houses the SQL Database artifact which the app uses to access user information and other files.

![The physical view diagaram](https://github.com/CiaranOtter/SCRUM_OF_THE_EARTH/blob/main/wiki_images/PhyicalView.png)

# Scenarios
The user can interact with the app through the metronome, tuner, tools, settings and practice log screens in order to input data into the system and receive feedback from the various functionalities of the app.

### Use Case Diagram
![](https://github.com/CiaranOtter/SCRUM_OF_THE_EARTH/blob/main/wiki_images/Musician%20Use%20Case%20Diagram.png)
