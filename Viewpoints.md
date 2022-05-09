# Logical View
### Class Description
**Metronome and Tuner**

The Metronome and Tuner classes make use of objects and classes provided by the Expo-AV library to play sound. The `ManualTuner`, `AutomaticTuner`, and `ChromaticTuner` are all types of Tuners.

**User Class**

The user object contains three attributes: `userID`, `password`, and `scheduleReference`, which will be stored in a SQL database. The User Class is linked to the Schedule Class on `scheduleReference` attribute.

**Schedule Class**

A user, provided they have a valid `userID`, can keep track of their practice schedule through the use of a Schedule object. Each Schedule object has the attributes, `taskName`, `startTime`, and `endTime`. A user is able to add, remove and edit objects in this class.

**Exercise**

An Exercise object has the attributes question, answer, and score. 

### State Diagram
![](https://github.com/CiaranOtter/SCRUM_OF_THE_EARTH/blob/main/wiki_images/Musician%20State%20Diagram.png)


# Development View
### Component Diagram
![](https://github.com/CiaranOtter/SCRUM_OF_THE_EARTH/blob/main/wiki_images/Musician%20Component%20Diagram.png)

# Process View
### Activity Diagram
![](https://github.com/CiaranOtter/SCRUM_OF_THE_EARTH/blob/main/wiki_images/Musician%20Activity%20Diagram.png)

### Sequence Diagram
![](https://github.com/CiaranOtter/SCRUM_OF_THE_EARTH/blob/main/wiki_images/Musician%20Sequence%20Diagram.png)

# Physical View
**Deployment Description**

User runs Musician App on their device which is supported by Expo Client. Expo runs the JavaScript files—including the React Native library. The server device houses the SQL Database artifact which the app uses to access user information and other files.

# Scenarios
### Use Case Diagram
![](https://github.com/CiaranOtter/SCRUM_OF_THE_EARTH/blob/main/wiki_images/Musician%20Use%20Case%20Diagram.png)
