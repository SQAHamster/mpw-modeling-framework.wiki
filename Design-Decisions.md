# Design Decisions

## Architecture

### Separate generated code and manual code by inheritance

Generate abstract classes and one-time stubs in a sub-package "*.impl".

* this is a typical approach to handle this problem
* no need for protection-regions, which can be cumbersome in version handling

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