Reducers are functions that take a state, an optional payload, and return a new state. A reducer has the type `Reducer<S, P>` with State S and Payload P, although this is just a type definition if you use TypeScript. You can omit specifying the signature (it will be checked later when adding the reducer to a store):

```typescript
const incrementReducer: Reducer<number, void> = state => state + 1;
const addReducer: Reducer<number, number> = (state, increment) => state + increment;

const clearTodosReducer: Reducer<string[], void> = state => [];
const
```

Reducers must be _pure_ functions (for every input they produce the same output). Additionally, they must perform _immutable_ operations. This includes creating immutable copies of _all levels of nesting_ of any updated properties on the state. See the [Redux docs on nested updates](http://redux.js.org/docs/recipes/reducers/ImmutableUpdatePatterns.html#updating-nested-objects) fore more details.

If a reducer decides that no changes are necessary, it is ok to return the current state instance (without creating an immutable copy).

