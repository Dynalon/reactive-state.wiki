Reducers are functions that take a state, an optional payload, and return a new state. A reducer has the type `Reducer<S, P>` with State S and Payload P, although this is just a type definition if you use TypeScript. You can omit specifying the signature (it will be checked later when adding the reducer to a store):

```typescript
const incrementReducer: Reducer<number, void> = state => state + 1;
const addReducer: Reducer<number, number> = (state, increment) => state + increment;

const clearTodosReducer: Reducer<string[], void> = state => [];
const
```
