![View model](https://github.com/Fumapps/mpw-modeling-framework/blob/master/bundles/de.unistuttgart.iste.sqa.mpw.modeling.mpw/model/export/viewmodel%20class%20diagram.svg)

# View Model Types

## GameViewInput

Defines the input interface for the view. On the one side it defines the "Controller" input methods. On the other side it provides the `ViewModel`.

## GameViewPresenter

Implements the `ViewInput` interface and processes the UI-logic. It contains the `ViewModel` to present information for the view.

## GameViewModel

A observable data structure which contains all relevant information which is displayed on the screen (from the UI-logic point of view).
