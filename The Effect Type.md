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

As we've seen before, the effect types have:


| Parameter    | Description                                                                                                                                                               |
| ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Success      | Types of values that an effect can output.<br><br>- `void`: Produces no useful information/doesn't return anything<br>- `never`: Runs until failure/forever               |
| Error        | The expected errors that can occur when executing an effect.<br><br>- `never`: When it can never actually error                                                           |
| Requirements | Contextual data required by the function. <br><br>It's stored in a collection called `Context`.<br><br>- `never`: no external requirements, `Context` collection is emtpy |

## Extracting inferred types

You can use the following utility types:

```ts
import { Effect, Context } from "effect"

class SomeContext extends Context.Service<SomeContext, {}>()("SomeContext") {}

// Assume we have an effect that succeeds with a number,
// fails with an Error, and requires SomeContext
declare const program: Effect.Effect<number, Error, SomeContext>

// Extract the success type, which is number
type A = Effect.Success<typeof program>

// Extract the error type, which is Error
type E = Effect.Error<typeof program>

// Extract the context type, which is SomeContext
type R = Effect.Services<typeof program>

SomeContext.key // => "SomeContext"
```

That's straight from the docs - main thing to note is that for context you get the `Services`, which is an interesting way to phrase/rephrase this. The services is probably narrower than what they like, but shows that commonly a service would be something you'd expect to find here.

