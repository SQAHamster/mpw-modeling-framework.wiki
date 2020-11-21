![View model](https://github.com/Fumapps/poly-hamster-simulator/blob/master/de.unistuttgart.iste.sqa.mpw.modeling.mpw/model/export/viewmodel%20class%20diagram.svg)

![Hamster view model](https://github.com/Fumapps/poly-hamster-simulator/blob/master/de.unistuttgart.iste.sqa.mpw.modeling.mpw/model/export/hamsterviewmodel%20class%20diagram.svg)

# View Model Types

## ViewInput

Defines the input interface for the view. On the one side it defines the "Controller" input methods. On the other side it provides the `ViewModel`.

## Presenter

Implements the `ViewInput` interface and processes the UI-logic. It contains the `ViewModel` to present information for the view.

## ViewModel

A observable data structure which contains all relevant information which is displayed on the screen (from the UI-logic point of view).
