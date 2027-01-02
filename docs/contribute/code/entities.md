---
---

!!! BUG
    This page is a stub.

    Please write the content.

Plan:

Introduce the idea of an "Entity"
- Internally, it's just an integer with a unique ID
    - (Actually that's a lie, we also have the required Metadata and Transform components)
- Thus, there's nothing really special about an Entity. It represents any arbitrary data store.
    - A common visualization is that the "World" is a database or spreadsheet.
    - Each row has a primary key, which is the EntityUid
    - And then each entity has a column for each component, with additional data.

Show off the YAML of creating a new prototype
- No components, just the bare minimum

Spawn that prototype ingame
- Using the sandbox menu
- Have VV open to edit/inspect it?

Then, what is a component?
- Components are how we add data to our entities.
- By default, entities only contain information about themselves (MetaData: name/prototype/etc, Transform: location).

How does this compare to inheritance?
- It's the difference between composability (has-a) and inheritance (is-a).
- Inheritance is popular in the OOP world as it's common in a lot of scenarios to have code specialize other parts, or to directly extend.
- But for a video game, we want to be able to reuse as much as possible.
- One of the really painful parts of inheritance is needing to fit an inheritance tree, which is very very hard to deal with.
    - If I want to make a sentient wall, how do I inherit that? C# does not have double inheritance, so if there was a "sentient" class and a "wall" class, how would I hook that up?
- Thus, we use Components, which are arbitrary pieces of state.
    - We can say that something is sentient by just adding a "SentientComponent" to it.
    - If something has that component, then we run the sentience code on it, no matter what other qualities it has.
- This also gives us a great amount of extensibility and dynamism. You can't change inheritance at runtime as that's built into the executable (vtables, our beloved), but we can represent and read arbitrary data very easily.

Build something using only preexisting components:
- Find a small thing that can be made with only YAML that's interesting enough but not that bad.
- Preferably with assets
    - Maybe one of those unfinished monster sprites from lavaland?

Maybe cover the entity lifecycle here?
