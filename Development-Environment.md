So you wanna develop for Leaf eh? First thing first, it's crucial to have read this document before heading onto the journey of becoming a leaf developer. This document will direct you away from hidden pit falls and increase your productivity as a leaf developer. I will end with wishing you good luck on the journey. Remember #NeverGiveUp that's how we roll over here.

The production code is on GitHub's main branch, this branch is protected and can not be push to directly. To make changes to this directory clarify your batch and create a branch. Make the changes then make a pull request, this pull request needs to pass the test and approved by a number of reviewers. The production code is connected to the production firebase projects, for development you will use another development focused firebase project which should mirror the production project. Since firebase required billing for use of firebase cloud functions, and regarding the hassel of pushing functions for debugging. The more efficient way for testing cloud function will be to use the local firebase emulator suite instruction are given later on this page.

### Firebase Development Project
To get access to the development focused firebase project head on to google.firebase.com. Login into your account, Go to console and you should have access to the lead-dev-f39xx project, if this is not the case get in touch with your mentor or one of the administrator to get this fixed. Once you have access, click on the project, then click on the Leaf Dev iOS or Leaf Dev Android icon under the Leaf Dev title, then click the settings gear icon, from there scroll down until you se a download button for google-services.json if under Leaf Dev Android or GoogleService-Info.plist if under Leaf Dev iOS. Download both of them, after cloning the repo place google-services.json in this path leaf/android/app/google-service.json and GoogleService-Info.plist under leaf/iOS/Runner/GoogleService-Info.plist PS: the file is not in that path before you place it there. You have now connect you local repo to the development based firebase project, Hurray!

### Firebase Local Emulator Suite
You will increase cloud function development by developing locally official docs here: (but we will diverge from it a little bit)
https://firebase.google.com/docs/emulator-suite

Start with installing npm instructions for Mac:
```
brew install node
```

Then Install Firebase CLI (alternative way >curl -sL firebase.tools | bash)
```
npm install firebase-functions@latest firebase-admin@latest --save
```
```
npm install -g firebase-tools
```

Login to be able to deploy to the project
```
firebase login
```
Initialize the setup inside the project
```
firebase init
```
For most of the selection the defaults are good enough for those a choice is needed there are screenshots below:

Which Firebase CLI features do you want? This is to get a copy of the features from firebase locally, you can choose the ones you need, the default choice is to select all the app uses:
* Database
* Firestore
* Functions
* Storage
* Emulators

Project Setup
* Use an existing project

You should then choose:
* Leaf-Dev-f3914

What language would you like to write cloud functions?
* Typescript

ESLINT
* n

Emulators Setup:
* Authentication Emulator
* Firestore Emulator
* Functions Emulator
* Database Emulator
* Storage Emulator

Would you like to install the emulators now?
* Y

Last thing is to uncomment the FIREBASE EMULATOR code lines in lib/main.dart and functions/src/index.ts !!! MAYBE NOT NEEDED AFTER STORAGE MULATOR INTRO

Start the emulator 
```
firebase emulators:start
```
To export changes made on the firestore use (needs to be done while emulator is running, from another terminal)
```
firebase emulators:export ./dir
```
To import changes saved use
```
firebase emulators:start --import=./dir
```
To export on closing after importing a file use
```
firebase emulators:start --import=./dir --export-on-exit
```

PS: a file with examples of books should be in the project with name /firestore-data and commercial examples should be in /commercial-data

Java is needed to run firestore (Mac instructions)
```
brew install java
```
then make a symlink. if the file does not exist or need to be updated, there is a nice explanation on how to achieve this in the linked medium article.
https://medium.com/firebase-developers/how-to-import-production-data-from-cloud-firestore-to-the-local-emulator-e82ae1c6ed8 

When testing cloud functions you write in Typescript. To test the functions they need to be compiled to javascript, when testing it can be cumbersome to compile all the time and a shortcut for ease is found here: https://firebase.googleblog.com/2018/01/streamline-typescript-development-cloud-functions.html 
```
./node_modules/.bin/tsc --watch
```

Deploy changes
```
firebase deploy
```
Deploy only functions changes
```
firebase deploy --only functions
```
When creating a collection group query, remember to save the link for creating it so that it also can be added to the production database i.g.
https://console.firebase.google.com/v1/r/project/production-database-name/firestore/indexes?create_exemption=Ck5wcm9qZWN0cy9sZWFmLWU1MmFhL2RhdGFiYXNlcy8oZGVmYXVsdCkvY29sbGVjdGlvbkdyb3Vwcy9mb2xsb3dpbmcvZmllbGRzL2lzYm4QAhoICgRpc2JuEAE

### Create new Dev Environment
If you need to make a clean dev environment, for the firebase backend this can be done with making a new firebase project. Then use leaf Helper directory to:
* Add books
* Make titles

Then inside the firebase console:
* Enable authentication
* Copy over firestore rules and indexes from prod 
* Copy over realtime db rules
* push cloud function
* Setup crashlytics