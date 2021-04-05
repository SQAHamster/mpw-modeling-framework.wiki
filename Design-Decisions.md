# Design Decisions

## Code generation

### Tooling

* use EMF / Ecore to model class diagrams
* use Xpand to generate code
* use QVTo to perform model2model transformations
* use Henshin to model necessary transformations to realize commands (= modifying behavior)
    * e.g. move the hamster
* use Xtext to build a simple OCL-like query language to realize constraints (queries and pre-/post-conditions)
    * e.g. checking if the front cell is clear
* in target-simulator project use Maven
    * Motivation: already used in RSS-hamster-simulator, works good with current infrastructure

## Architecture

### Follow the Model-View-ViewModel pattern with separate Presenter classes

* the ViewModel pattern (compared to MVVM) is a powerful way to decouple the UI framework
    * while allowing well-defined testing possibilities
* But: MVVM allows to mix UI logic with the ViewModel in one class
    * this is not desired, since implemented observer in a ViewModel with multiple fields can simply make up hundreds of LOC
    * Rule for this project: extract the UI logic into separate Presenter class
    * keep the ViewModel as an observable data-structure
* Presenter has the responsibility to fill the ViewModel
* Presenter receives the user input / UI-event handling (might be separated into a further UI-Controller class)
    * for this it inherits a ViewInput interface
    * this allows later composition to multi-ViewInputs or to distribute the ViewInput over web via proxy/stub

***

### Separate generated code and manual code by inheritance

Generate abstract classes and one-time stubs in a sub-package "*.impl".

* this is a typical approach to handle this problem
* no need for protection-regions, which can be cumbersome in version handling

***

### Undo / Redo

#### Option A: Complex Undo

For each graph transformation do not only generate the "forward" rules, but also backward rules.

For example: Hamster moves is a change from its position to the "next" position (remove one edge, set one edge). The undo rule would be easy to realize by reversion.

**Advantages**

* No need for basic entity model extensions to track modifications

**Drawbacks**

* Destructive rules cannot be realized, e.g. initTerritory has to clear the previous cells: the previous state cannot be known at generation time
* Can be complex for e.g. initTerritory

#### Option B: Primitive commands

The entity model is enriched by primitive commands like _SetPropery_, _AddEntity_ or _RemoveEntity_. This can be easily generated inside the entity model.

**Advantages**

* relatively easy and straightforward solution
* works with any commands, also more complex inits

**Drawbacks**

* entity model has to be enriched, primitive commands have to be implemented
* transaction points have to be regarded (one undo shall cover multiple primitives)

**Decision**: Use option B, since the possibility to create an Editor-UI shall not be blocked, which shall provide init-Undo/Redo.

***

### C++ Dependency Management

The C++ simulator needs to retrieve the C++ MPW Simulator framework as a dependency.
For this, two ways can be used, which will be compared in the following.

#### Option A: Prebuilt binaries

The MPW framework is published as an executable, and then retrieved in the right variant for the local system.

**Advantages**

* No recompile of the dependency code necessary
* More "natural" way of dependency management

**Drawbacks**

* The local platform and compiler settings have to be compatible to the prebuilt executables, which is not always easy to ensure
* It is hard to prebuild all these artifacts, since the build process needs to be performed on all platforms for every deploy (Windows, MacOS, Linux, ...)
* Since the MPWs deal with learning, the dependency is only a blackbox without sources. The sources have to be attached separately to allow students to dive into internals.

#### Option B: Clone and build sources locally

Like the common method to depend on GoogleTest or Boost, the sources are cloned / downloaded and built locally with the same compiler like the target project.

**Advantages**

* No need for prebuilding artifacts for a wide range of platforms
* CMake has built in support, if the dependency project also is build with CMake (which is the case for MPW Simulator Framework)
* The sources are automatically available for students, which allows to navigate to the cpp files

**Drawbacks**

* Build time increases


**Decision**: Use option B, since with CMake it is easy to integrate the dependency via sources. Also, the MPW Simulator Framework isn't large, so the build times won't increase significantly.

***

### Henshin handling of out parameters

For an efficient initTerritory (or other init<Stage>) the `next` tile and `firstInRow` tile are explicitly stored in variables.
Henshin does not know about global variables, but the handling of out/inout parameters.
This way, these "variables" are passed from unit to unit to avoid costly searches for an obvious next tiles.

The design question is, how this is implemented in the generated code.

#### Option A: Global Variables on Command-Class level

For each out-parameter a variable on the command class is introduced. It will be refered by each unit which has a _out_ or _inout_ parameter with the same name.

**Advantages**

* Simple implementation
* Can handle multiple out parameters easily

**Drawbacks**

* Semantics change, since no Unit can now work on the variables as a copy
* all out parameters with same name have to carry the same type

#### Option B: Return based Variables

Like the semantics of the out parameters, they are returned back from a method.

**Advantages**

* Same semantics like in henshin
* most powerful

**Drawbacks**

* Multiple out-parameters are more difficult to implement in some languages like Java

#### Option C: Global Variables on Command-Class level with Retainment

Introduces global variables like Option A, but makes a copy of the value before calling sub-units and restores the value, if the value shall not change.

**Advantages**

* Can handle semantics like in henshin, if types of parameters with same name are equal
* More simple than B
* Can be implemented in both C++ and Java the same way

**Drawbacks**

* More complex than A
* all out parameters with same name have to carry the same type

**Decision**: Use option B, since the semantics of local units has to be supported. In Java a simple `OutParameter<T>` wrapper can be used to achieve the semantics of multiple output parameters.

***