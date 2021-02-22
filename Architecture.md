## Architecture

![Architecture](https://github.com/Fumapps/poly-hamster-simulator/raw/master/documentation/graphics/architecture.svg)

The **Simulator Core Model** represents the main component, where most of code is generated and modeled behavior is integrated.
It provides an API for clients to create games, build stages or interact with actors by their commands and queries.
For internal access, the core model provides several _roles_ which represent dedicated interfaces for use-cases like reading information, processing game commands or building a stage.
Further, state information can be observed by the observer pattern.

The **UI Logic** and **View Model** represent another combined component, which depends on the core model.
By using a view-model, relevant information which is rendered on screen is defined as an in-memory representation.
It acts as a simple, observable data-structure which can be observed by code based on a concrete UI framework.
A presenter class represents the implementation of the UI logic and is responsible to fill or update the view-model.
For the UI component, only data structures and class stubs are generated.
The UI logic itself has to be implemented manually, since generating this code is out of scope of this project.

On the left side the **UI Framework** component is depicted, which is handled as an infrastructural detail of the architecture and therefore placed on an ''outside'' layer (see Uncle Bob's Clean Architecture).
It is responsible to render the view-model on the screen and obtain user input events to trigger the UI logic.
In case of Java, the framework _JavaFX_ is used.
For the C++ variant, the SDL is used as an application framework.
Alternatively, this component can be replaced by a test runner, which can interact with the whole UI logic for automated testing.

Last, the **Client Code** is shown below the core model.
It represents code which is implemented via an IDE of choice, like Eclipse or IntelliJ IDEA.
Through a delay mechanism, called commands on the core are processed with a delay to be able to follow changes on the rendered view.
