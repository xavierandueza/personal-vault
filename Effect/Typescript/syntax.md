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

### Why dependencies and not 