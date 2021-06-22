* Provider package is used to create a *MVVM* like architecture
* **Pages** and **widgets** includes UI element referring to the View
* **Providers** function as the ViewModel component containing the business logic as well as connecting the views to required services. Even if services used return a Future, the provider based on how the widget will use that data can decide to return a future or not.
* **Services** contain main code needed to talk to a specific service being a backend service like Firebase or a service talking to native features on a certain platform. IMPORTANT NOTE: services are not initialized in the *flutter way*, i.e. as a part of the widget tree, but are instead created once as global objects. Services connected to *firestore*, all services that uses futures would return a future.
* Models are used as a blueprint for the data used.

![Alt text](https://g.gravizo.com/source/custom_mark13?https%3A%2F%2Fraw.githubusercontent.com%2FTLmaK0%2Fgravizo%2Fmaster%2FREADME.md)
<details> 
<summary></summary>
custom_mark13
@startuml;
actor User;
participant "First Class" as A;
participant "Second Class" as B;
participant "Last Class" as C;
User -> A: DoWork;
activate A;
A -> B: Create Request;
activate B;
B -> C: DoWork;
activate C;
C -> B: WorkDone;
destroy C;
B -> A: Request Created;
deactivate B;
A -> User: Done;
deactivate A;
@enduml
custom_mark13
</details>