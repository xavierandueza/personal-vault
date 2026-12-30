## Succinctly, what is effect?

> Effect’s major unique insight is that we can use the type system to track errors and context, not only success values as shown in the divide example above.

## Typescript types data, not programs

Typescript, obviously by its name actually has types.

Types are used to talk about data going into/out of programs BUT it doesn't "type" the program itself.

This probably isn't exhaustive, but typing a program means knowing from the declaration of the function:
- what can fail
- what dependencies are required
- whether you can retry
- whether it can be interrupted
- etc

They call this "Programs as values" -> I suppose that this is quite similar to having a type as a value as well in TS land.

## Why?

Seems that its honestly for a lot of the same reasons as TS.

As things get bigger, more edge cases appear. You get to validate at build time why/how things should be working, and also it avoids a lot of code for ad-hoc try catching, you know exactly what errors can be thrown by a function to try and catch and I'm sure the list goes on.

Also, good dependency injection can be done too for this.

### Apparently better for agents

Since things won't compile if there's things not handled etc., it means that the agents have more to work with OOTB.

## Simple Example

If you have to take 2x numbers and divide one by the other, in classic TS you have:

```ts
const divide = (a: number, b: number): number => {
  if (b === 0) {
    throw new Error("Cannot divide by zero")
  }
  return a / b
}

divide(4, 2) // => 2
divide(4, 0) // error thrown
```

Pretty easy to forget to add the error checking/try catch above.

Using effect:

```ts
import { Effect } from "effect"

const divide = (a: number, b: number): Effect.Effect<number, Error, never> =>
  b === 0
    ? Effect.fail(new Error("Cannot divide by zero"))
    : Effect.succeed(a / b)

Effect.runSync(divide(4, 2)) // => 2
```

So we define the fails, and succeeds. We actually now **return the error value rather than throw an exception**.