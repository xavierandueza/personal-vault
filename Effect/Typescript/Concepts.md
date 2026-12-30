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

Borrowing from some rust concepts that I know about, types