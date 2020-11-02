![MPW meta model](https://github.com/Fumapps/poly-hamster-simulator/blob/master/de.unistuttgart.iste.modeling.mpw/model/mpw%20class%20diagram.svg)

# Entity Types

## Stage

Represents the 2D grid-based world which consists of `Tile`s.
A stage is able to process commands, e.g. to initialize the tiles.

_Example Hamster-Simulation_: Inherited by `Territory` which can contain `Grain`s, `Wall`s and `Hamster`s.

## Tile

Represents one place on the 2D grid and defines a unique `Location`, which stores the column and row indices.

## TileContent

Represents a component which might be placed on a `Tile`.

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

## CommandStack

`TODO`

## GameCommand

Defines the basic type of a command which can be processed by an `Actor` or the `Stage`.
It provides the ability to: _execute_, _undo_ or _redo_.

_Example Hamster-Simulation_: `TODO`

## EditorCommand

A special sub-type of `GameCommand` which is **not undoable** and usually allows to initialize the entities.

_Example Hamster-Simulation_: `TODO`