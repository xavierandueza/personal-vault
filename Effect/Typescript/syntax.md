## Effect.Effect

There are 3x things that are needed for an Effect:

1. The type of the return value on success
2. What errors can occur (if they can)
3. What additional info/dependencies are required

```
         ┌─── Produces a value of type number
         │       ┌─── Fails with an Error
         │       │      ┌─── Requires no dependencies
         ▼       ▼      ▼
Effect<number, Error, never>
```

### Why dependencies and not just input args?

> ...tracking context allows you to provide additional information to your functions without having to pass in everything as an argument. For example, you can swap out implementations of live external services with mocks during your tests without changing any core business logic.

So it's probably best for things that are considered outside of the domain/boundary of the application. Databases, 3rd party services etc.