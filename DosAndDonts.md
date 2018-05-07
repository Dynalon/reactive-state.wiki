Do's / Dont's
----

Here are some *Dos* and *Don'ts* for reactive-state:


### Prefer selectors in .watch() over `map` operator

When using .watch(), always provide a selector function that picks exactly the properties from the state that you are interested in:

```typescript
const store = Store.create({
    counter: 0,
    todos: ["Walk dog", "Learn RxJS"]
});
```
**Do:**
```typescript
const todos = store.watch(state => state.todos);
```

**Don't:**
```typescript
const todos = store.watch().pipe(map(state => state.todos))
```
Reasoning: `.watch()` performs a shallow-equal check on the return value of your selector function (`state => state.todos`). That way, only if the todos array changes, a new value will be emitted. By using `.watch()` without any arguments, the identity function `state => state` is used. The shallow-equal check is still performed, but if for example the `counter` property changes, a new value on the `todos` observable will be emitted - even though the list of todos did not change!


### TODO: Add more Dos/Donts here (feel free to contribute!)