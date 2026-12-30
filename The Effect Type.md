## What is the Effect type?

It's a description of an operation that is lazily executed.

### What do we mean by lazy?

It means that the Effect isn't run immediately on creation, it just defines a program.

That program is used later with the actual information to execute.

## The general form

```
         ┌─── Represents the success type
         │        ┌─── Represents the error type
         │        │      ┌─── Represents required dependencies
         ▼        ▼      ▼
Effect<Success, Error, Requirements>
```

This is also represented in the [[syntax#Effect.Effect]] -> but that doesn't have the actual proper types like this general form has.

It will succeed and return type `Success`, fail with a type `Error`, and may contain dependencies of the type `Requirements`.

### Conceptually as normal TS

*Conceptually* only it can be worthwhile thinking of this as being:

```ts
type Effect<Success, Error, Requirements> = (
  context: Context<Requirements>,
) => Error | Success
```

BUT this isn't the whole picture really - since an Effect isn't actually a function, they can model sync, async functions in one go.

## Other details

Effects are:

- Immutable
- Model interactions and DON'T perform actions themselves.
	- they simply model or describe "effectful" interactions.

## To execute

In order to execute an effect, in TS you must use the Effect Runtime System. That interprets the Effect into an interaction with external state.

Apparently this happens "at a single entry point in (the) application", ie on initialization/compilation in main function for example.

## Type Parameters