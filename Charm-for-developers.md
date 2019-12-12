This is an overview of what Charm is and how it works.

## Motivation

## Basic structure

There's two fundamental pieces to Charm: the Element objects, and the UI object.

The **UI object** stores a tree of elements. It provides a method-chaining based API for creating elements and getting/setting their properties. The user tells the UI object to recreate the element tree every frame. Internally, the UI object clears out and reuses tables from the previous draw frame so that it's not constantly creating and discarding tables.

**Element objects** are rectangles that can hold other rectangles. Most element objects also have some sort of visual representation. Element objects are where most of Charm's core functionality lives. Instances of element classes are added to the UI object's element tree. Each element class has:
- Getters, which are functions in the `ElementClass.get` table
- Setters/doers, which are functions in the root of the class
- Callbacks, like `new` and `beforeDraw`

The `draw` function is where an element draws itself and its children and detects mouse events. Note that the persistent state of the element lives in the UI object.