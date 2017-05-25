In Reactive-State, any Observable can be an Action. The items emitted by the Observable will be picked up by the reducer that is registered together with an action via the `.addReducer()` function on the store.

There is a custom `Action` class exposed by Reactive-State that derives from the RxJS built-in `Subject` class. Actions thus implement the `Observable` as well as the `Observer` interface. Additionally, Actions in Reactive-State can have an optional  `name` assigned to them which should be a string constant. The name currently serves no purpose and is reserved for future usage (action replaying, logging, dev tools etc.).

Creating Actions
----

To create an action, just create a new instance of the `Action` class or create an Observable:

```typescript
const incrementAction = new Action<void>();
const namedAction = new Action<number>("INCREMENT");
const customAction = new Observable<P>(observer => { /* ... */});
const timerAction = Observable.interval(1000);
```

Dispatching actions
----

When using the `Action` class, just call the `.next()` function and pass the payload as argument:

```typescript
incrementAction.next();
namedAction.next(10);
```

Note: Payloads should be plain objects or of primitive data type (`boolean`, `number`, `string`, `Array`, `null`, `undefined` (`void` in TypeScript)) or a mix of Arrays of those types (think "serializable").

Dispatching an action will not trigger anything, if there are no reducers assigned for that action. See the Section on [Reducers](Reducer) for more info.
