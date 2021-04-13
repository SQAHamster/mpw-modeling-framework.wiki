# Entity Types

![MPW meta model](https://github.com/Fumapps/mpw-modeling-framework/blob/master/bundles/de.unistuttgart.iste.sqa.mpw.modeling.mpw/model/export/mpw%20class%20diagram.svg)

## MiniProgrammingWorld

Represents the root class of the world. It contains the `Stage` and the `CommandStack`.

## Stage

Represents the 2D grid-based world which consists of `Tile`s.
A stage is able to process commands, e.g. to initialize the tiles.

_Inherits_: `Entity` from command-package.

_Example Hamster-Simulation_: Inherited by `Territory` which can contain `Grain`s, `Wall`s and `Hamster`s.

## Tile

Represents one place on the 2D grid and defines a unique `Location`, which stores the column and row indices.

_Inherits_: `Entity` from command-package.

## TileContent

Represents a component which might be placed on a `Tile`.

_Inherits_: `Entity` from command-package.

_Example Hamster-Simulation_: `Grain`, `Wall` or `Hamster`.

## Actor

Special sub-type of `TileContent` which represents the client object on the `Stage`.
An actor provides the typical commands to control the game state like movement.
Additionally it provides several queries to obtain game state information.

_Example Hamster-Simulation_: `Hamster` with `Move`, `PickGrain`, `PutGrain` or `TurnLeft` commands and `FrontIsClear`, `MouthEmpty`, `Direction`, or `Location` queries.

## Prop

Represents a requisite on the `Stage` which has no own commands.
A prop can have the ability to block a `Tile`, so no `Actor` is able to move on it.

_Example Hamster-Simulation_: `Grain` or `Wall`.

# Commands

![MPW meta model](https://github.com/SQAHamster/mpw-modeling-framework/blob/master/bundles/de.unistuttgart.iste.sqa.mpw.modeling.mpw/model/export/command%20class%20diagram.svg)

## Entity

Base class of an entity which defines property modifications used by commands. It makes use of `Object`s to provide a reflection-like possibility to set values by property-names.

Note: In Java it can be simply realized by reflection, but in languages like C++ not.

### Object

Represents a base type of any value. In java this is simply the type `java.lang.Object`. In C++ this may be an union of possible values: it can be a primitive value like integers, booleans or strings. Alternatively it can be a reference/pointer.

## Command

Defines the basic type for `PrimitiveCommand` or `CompositeCommand` which represent behavior which can be executed.
It provides the ability to: _execute_, _undo_ or _redo_.

Commands are processed in context of an `Actor` or the `Stage`.

## CommandStack

Tracks the executed `Command`s which allow to undo and redo their behavior.

## PrimitiveCommand

Defines a primitive command which can set, add or removes values regarding to a property of an `Entity`.

### AddEntityCommand

A primitive command which adds an entity to a collection property.

### SetPropertyCommand

A primitive command which sets a generic value (`Object`) to a property.

### RemoveEntityCommand

A primitive command which removes an entity from a collection property.

## CompositeCommand

A more complex type of commands which makes use of multiple sub-commands. Usually the sub-commands are `PrimitiveCommand`s.

_Example Hamster-Simulation_: Game commands: `Move`, `PickGrain`, `PutGrain` or `TurnLeft`. Editor commands: `InitTerritory` or `InitHamster`.