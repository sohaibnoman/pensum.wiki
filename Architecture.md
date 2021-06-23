## Components
* Provider package is used to create a *MVVM* like architecture
* **Pages** and **widgets** includes UI element referring to the View, which reflects the modal and are reactive by that they change the modified parts when the model is re declared.
* **Providers** function as the ViewModel component containing the business logic as well as binding the views to the modals. Even if services used return a Future for the model, the provider based on how the widget (View) will use that data can decide to return a future or not.
* **Services** contain main code needed to talk to a specific service being a backend service like Firebase or a service talking to native features on a certain platform. IMPORTANT NOTE: services are not initialized in the *flutter way*, i.e. as a part of the widget tree, but are instead created once as global objects. Services connected to *firestore*, all services that uses futures would return a future.
* Models are used as a blueprint for the data used. Models should be immutable and not changeable from inside, this is improvements from the imperative way where methods change the data and we wont know where to check to get the current values. When models are immutable they can only be changed when they are re declared in the constructer body i.e. declarative programming.

### Data flow chart

![Data Flow Chart](https://github.com/sohaibnoman/leaf/blob/main/screenshots/data_flow_chart.png)

## Dependencies

### Firebase

Firebase is essential dependency in Leaf, it cover the the complete back-end service including authentication, databases, storage, notifications and presence management. In this guid we will try to cover how firebase is used in this application and what some og the used philosophies are and what they try to achieve.

### Firestore

Firestore is store the majority of the data used in the app, the application is a heavy CRUD app without the firestorm data, there wont be a lot of data in the app. The first philosophy in firestore is to double store data i.g. Profile information might be in profiles, but will also be in deals and messages as they need the user name and user profile image. This goes against the convention, but is used as its more beneficial for our usage, why is that you may ask, lets look at some of the benefits:

1. Data is more often read than written, i.e. when a user edits some information we need to make that edit fr maybe 2-3 documents, but this wont happen every day, every day the user open the app. While reading the data will load multiple documents let say for the recipients (persons the user have a chat with) can possible be loaded multiple times a day, each day. For each recipient data we need to load the user information as well i.e 2 document for 10 recipients 2\*10\*(number loaded each day)*(number of day). In the long run this wont scale in our favor
2. In flutter for each recipients we need to have a user document loaded in a stream builder which can be much code stacked together, it's easier to just load a document. You might wonder what about user updated in a single document, this can be achieved by cloud functions.

Under is a graph for how database is stored in the firestore:
![Firestore Chart](https://github.com/sohaibnoman/leaf/blob/main/screenshots/firestore_chart.png)