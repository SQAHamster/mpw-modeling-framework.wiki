## MDE Approach

* All needed Commands are relatively simple and can be expressed with simple graph-transformations
* There is always a “this” object, from where the matching can start
    * by an Actor like Hamster
    * or by the Territory
* There is max. one PAC with a one-to-many relation
* There are multiple PACs with simple one-to-one relations
* There are only NACs with one-to-one relations
* There are simple attribute PACs needed, for direction or location checks
* There is only one match per rule required
    * any non-determinism is solved by returning the first match
* The graph-transformations are DAGs
 
## Roles

**student**: a client which primarily uses the public Hamster-API to control the hamster in the grid-based world. For this only the “black-box” API is used.

**developer**: a programmer or modeler of the available Commands or Queries of the simulator. For this the internal API has to be available to have full control to the simulation model.

## Requirements

The requirements for this project are categorized as follow:

**API**: Specify requirements for the final simulator API which is used by clients like students.

**PLT**: Specify platform requirements of the final simulator like the portability to Java and C++.

**UI**: Specify UI simulation requirements like graphical representation of the game state.

**HCMD**: Specify concrete Hamster commands to control the hamster in the simulation world.

**TCMD**: Specify concrete Territory commands to build the territory and its tile contents.

**HQRY**: Specify concrete Hamster or Territory queries to query information about the simulation state.

**MDE**: Specify requirements for the Model-Driven Engineering approach to develop the hamster-simulation.

**NONF**: Specify non-functional requirements.

| ID       | Requirement                                                                                | User Story                                                                                                                       | Importance   | Notes                                    |
|----------|--------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|--------------|------------------------------------------|
| API-010  | Generated Hamster-API shall be compatible to the RSS-Simulator                             | As a student I want to use the existing RSS-Examples with the new simulator.                                                     | SHOULD HAVE  |                                          |
| API-011  | The Hamster-API shall provide an Input-Interface to write strings to the Game Log          | As a student I want to be able to write Strings to the game log.                                                                 | MUST HAVE    | write(String)                            |
| API-012  | The Hamster-API shall provide an Input-Interface to read user inputs from the simulator UI | As a student I want to be able to read user Inputs from the simulator UI.                                                        | MUST HAVE    | readNumber and readString                |
| API-020  | The simulator-model provides a “internal” API which exploits model-access                  | As a developer I want to have access to the underlying Entities to have full control and observer mechanisms.                    | MUST HAVE    |                                          |
| API-030  | The Hamster-API shall provide loading territories from files                               | As a developer / student I want to be able to load territories from files.                                                       | MUST HAVE    |                                          |
| API-031  | The Hamster-API shall provide saving territories to files                                  | As a developer / student I want to be able to store territories to files.                                                        | NICE TO HAVE |                                          |
| UI-010   | The UI shall render the current game state.                                                | As a student I want to see a game state by graphical UI representation                                                           | MUST HAVE    | hamster(s), grains, walls                |
| UI-011   | The UI shall delay between game commands.                                                  | As a student I want to be able to observe the sequence of commands by animation delays.                                          | MUST HAVE    |                                          |
| UI-020   | The UI shall provide stop and resume buttons.                                              | As a student I want to control the game animation.                                                                               | MUST HAVE    |                                          |
| UI-021   | The UI shall provide undo / redo buttons to control client commands.                       | As a student I want to be able to undo / redo my processed game commands.                                                        | MUST HAVE    | No initialization commands included.     |
| UI-022   | The UI shall provide a speed control.                                                      | As a student I want to control the speed of the animation delays.                                                                | SHOULD HAVE  |                                          |
| PLT-010  | Java Hamster-Simulator shall be usable in Eclipse                                          | As a student I want to program in Eclipse to control the Hamster-Simulator.                                                      | MUST HAVE    | TODO : Concrete Java & Gradle Version    |
| PLT-011  | Java Hamster-Simulator shall be usable in IntelliJ                                         | As a student I want to program in IntelliJ to control the Hamster-Simulator.                                                     | MUST HAVE    | TODO : Concrete Java & Gradle Version    |
| PLT-020  | C++ Hamster-Simulator shall be usable in Visual Studio                                     | As a student I want to program in Visual Studio (C++) to control the Hamster-Simulator.                                          | MUST HAVE    | TODO : Concrete VS-C++ Version           |
| PLT-021  | C++ Hamster-Simulator shall be usable in Linux environment and GCC Compiler.               | As a student I want to program C++ code on a Linux environment and compile it with GCC to control the Hamster-Simulator.         | MUST HAVE    | TODO : Concrete GCC Version              |
| PLT-030  | Hamster-Simulator shall be usable in Jupyter Notebooks                                     | As a student I want to program directly in a Jupyter Notebook to control the Hamster-Simulator.                                  | NICE TO HAVE |                                          |
| HCMD-010 | Hamster-Model provides a Move-Command                                                      | As a student I want to move the Hamster to the front tile.                                                                       | MUST HAVE    |                                          |
| HCMD-011 | Hamster-Model provides a TurnLeft-Command                                                  | As a student I want to turn the Hamster’s direction to the left.                                                                 | MUST HAVE    |                                          |
| HCMD-012 | Hamster-Model provides a PickGrain-Command                                                 | As a student I want to pick an available grain from the current location.                                                        | MUST HAVE    |                                          |
| HCMD-013 | Hamster-Model provides a PutGrain-Command                                                  | As a student I want to put a grain to the current location.                                                                      | MUST HAVE    |                                          |
| HCMD-020 | Hamster-Model provides a InitHamster-Command                                               | As a developer I want to be able to initialize a hamster with its initial location, direction and amount of grains in its mouth. | MUST HAVE    | This is an INTERNAL command.             |
| TCMD-010 | Hamster-Model provides a AddGrainsToTile-Command                                           | As a developer I want to add grains to a tile in a given territory.                                                              | MUST HAVE    |                                          |
| TCMD-011 | Hamster-Model provides a AddWallToTile-Command                                             | As a developer I want to add walls to a tile in a given territory.                                                               | MUST HAVE    |                                          |
| TCMD-012 | Hamster-Model provides a ClearTile-Command                                                 | As a developer I want to clear the contents of a tile in a given territory.                                                      | MUST HAVE    |                                          |
| TCMD-020 | Hamster-Model provides a InitTerritory-Command                                             | As a developer I want to be able to initialize the territorium with a given columns and rows count.                              | MUST HAVE    | This is an INTERNAL command.             |
| TCMD-021 | Hamster-Model provides a InitDefaultHamster-Command                                        | As a developer I want to be able to initialize a hamster with its initial location, direction and amount of grains in its mouth. | MUST HAVE    | This is an INTERNAL command.             |
| HQRY-010 | Hamster-Model provides a IsFrontClear-Query                                                | As a student I want to query if the front tile is clear.                                                                         | MUST HAVE    |                                          |
| HQRY-011 | Hamster-Model provides a GrainAvailable-Query                                              | As a student I want to query if the current location has any grain.                                                              | MUST HAVE    |                                          |
| HQRY-012 | Hamster-Model provides a MouthEmpty-Query                                                  | As a student I want to query if the Hamster has no grain in its mouth.                                                           | MUST HAVE    |                                          |
| HQRY-013 | Hamster-Model provides a GetLocation-Query                                                 | As a student I want to query the current location of the Hamster.                                                                | MUST HAVE    |                                          |
| HQRY-014 | Hamster-Model provides a GetDirection-Query                                                | As a student I want to query the current direction of the Hamster.                                                               | MUST HAVE    |                                          |
| MDE-010  | Generated API is documented                                                                | As a student I want that each method on the Hamster-API is documented.                                                           | SHOULD HAVE  |                                          |
| MDE-020  | Model simple Commands via Henshin                                                          | As a developer I want to model all non-internal commands as graph transformations.                                               | MUST HAVE    |                                          |
| MDE-021  | Model internal (initialization) Commands via Henshin                                       | As a developer I want to model INTERNAL commands as graph transformations.                                                       | SHOULD HAVE  |                                          |
| MDE-022  | Generate simplified Undo-Transformations                                                   | As a developer I want that generated commands also provide undo transformations.                                                 | NICE TO HAVE | Fallback: property-observable-based undo |
| MDE-030  | Model Queries via OCL-like syntax                                                          | As a developer I want to model queries via an OCL-like DSL.                                                                      | MUST HAVE    |                                          |
| MDE-031  | Modeling Queries provides Intelli-Sense                                                    | As a developer I want to model be assisted with Intelli-Sense when modeling queries.                                             | NICE TO HAVE |                                          |
| MDE-040  | Model Constraints for commands                                                             | As a developer I want to add pre- and post-conditions to commands.                                                               | SHOULD HAVE  | Generated into command code              |
| MDE-041  | Generate constraints also as valid JML comments                                            | As a developer I want that modeled constraints are added as valid JML comments to the generated Java-Commands.                   | NICE TO HAVE | Only as separate documentation           |
| NONF-010 | Performance of Commands                                                                    | As a developer I want that each hamster-command runs in under 100 ms in a 50 x 50 grid world.                                    | SHOULD HAVE  |                                          |
| NONF-020 | Testability of the hamster simulation                                                      | As a developer I want to be able to test the simulation integrated with its ViewModel, UI Logic and Simulation Model.            | SHOULD HAVE  |                                          |
| NONF-030 | Adaptability to other programming languages                                                | As a developer I want to be able to generate commands and queries also for other (OOP) languages like Python or JavaScript.      | SHOULD HAVE  |                                          |
| NONF-031 | Adaptability to similar Mini-Programming-Worlds                                            | As a developer I want to reuse the simulator-framework to build similar MPWs like Kara der Marienkäfer                           | SHOULD HAVE  |                                          |