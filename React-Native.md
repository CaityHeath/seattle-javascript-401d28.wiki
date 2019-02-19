### Getting Started 
Using expo is a grate way to start building a new Reactive Native app. 
globally install expo with the following command 
`npm i -g expo-cli`

Create a new React Native project by running the following command. 
`expo init {name}`
`cd {name}`
`npm start`

### Running the newly created React native app
Install the expo client mobile app on your phone and connect to the same wireless network as the computer your building on. 

### Modifying the app
Open `App.js` in your text editor and change some lines of code. The application will reload automatically when changes are saved. 

### Running you app on a simulator or virtual device
The pro of using Expo CLI is that it makes it easy to run a React Native on a physical device without needing to set up a dev environment. If you want to run you app on the iOS simulator or an Android Virtual Device you will need to set up your dev environment. 


There are two things that go into a react native app... The native code and the javascript code.
* Native code is written in Objective-C or Java and it manages the stuff native to the OS. 
* The JS code is used to incorporate APIs that can interact with the underlying native implementations. 

**There are two ways to update your react native app **
* OTA over the air
    * You send an update out, users download it and then the app updates. 
    * Send out a new JS bundle 
    * Very flexible but major changes should not be made this way as google/apple will get upset about it. 

* App store
    * You must re-compile the native code and re-bundle the JS
    * Shipping 100% new code which means you must go through a review process and waiting period. 

