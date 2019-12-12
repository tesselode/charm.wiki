This is an overview of what Charm is and how it works.

## Motivation

## Basic structure

There's two fundamental pieces to Charm: the Element objects, and the UI object.

The **UI object** stores a tree of elements. It provides a method-chaining-based API for creating elements and getting/setting their properties. The user tells the UI object to recreate the element tree every frame. Internally, the UI object clears out and reuses tables from the previous draw frame so that it's not constantly creating and discarding tables.

**Element objects** are rectangles that can hold other rectangles. Most element objects also have some sort of visual representation. Element objects are where most of Charm's core functionality lives. Instances of element classes are added to the UI object's element tree. Each element class has:
- Getters, which are functions in the `ElementClass.get` table
- Setters/doers, which are functions in the root of the class
- Callbacks, like `new` and `beforeDraw`

The `draw` function is where an element draws itself and its children and detects mouse events. Note that the persistent state of the element lives in the UI object.

## How the UI object stores and manages elements

The UI object has a pool of elements. Whenever a new element is created by `ui.create` or `ui.new`, the UI object looks through all of the elements in the pool to find that's unused. If all of them are currently in use, it creates a new table. Otherwise, it clears out and reuses an old one.

When the UI object clears out an element table, it sets all of the values to `nil`, unless the value is a table, in which case it clears out all of that table's values (this is useful for things like color properties - we can reset a color property without discarding the table that holds the rgba values). Element classes have a `preserve` field that tells the UI object which keys to leave untouched.

## How element positioning works

Each element has internal properties that define its dimensions: `_x`, `_y`, `_width`, and `_height`. (`_x` and `_y` represent the top-left corner of the rectangle). The position getters and setters take an optional `anchor` argument - a number from 0-1 - which defines the point along the axis to get the position of or set to the target position. For example, setting `x` with an anchor of `.5` sets the horizontal center of the element.

This anchor is stored so that future changes to the element's width or height can keep the anchor at the same point.