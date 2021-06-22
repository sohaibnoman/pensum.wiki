### Packages
* Provider package is used to create a *MVVM* like architecture
* **Pages** and **widgets** includes UI element referring to the View
* **Providers** function as the ViewModel component containing the business logic as well as connecting the views to required services. Even if services used return a Future, the provider based on how the widget will use that data can decide to return a future or not.
* **Services** contain main code needed to talk to a specific service being a backend service like Firebase or a service talking to native features on a certain platform. IMPORTANT NOTE: services are not initialized in the *flutter way*, i.e. as a part of the widget tree, but are instead created once as global objects. Services connected to *firestore*, all services that uses futures would return a future.
* Models are used as a blueprint for the data used.

### Data flow chart

\-------------------------------------------------------------------------------\
|<pre>                               Firebase                                   <\pre>|\
\-------------------------------------------------------------------------------\
        |                         |
        V                         V
\-------------------       ------------------\
|  Auth Service   |       |  Book Service  |
\-------------------       ------------------\

![Flow Chart](https://github.com/sohaibnoman/leaf/blob/main/screenshots/flow_chart.png)

### Dependencies