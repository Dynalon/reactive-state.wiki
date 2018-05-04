In reactive-state, any observable can be an action. The items emitted by the observable will be picked up by the reducer that is registered together with an action via the `.addReducer()` function on the store.

There is a custom `Action` helper class exposed by reactive-state that derives from the RxJS built-in `Subject` class. Actions thus implement the `Observable` as well as the `Observer` interface. Additionally, Actions in reactive-state can have an optional  `name` assigned to them which should be a string constant. The name is completely optional and only used for development and debugging (i.e. dev tools integration).

Creating Actions
----

To create an action, just create a new instance of the `Action` class or create an Observable:

```typescript
const incrementAction = new Action<void>();
const namedAction = new Action<number>("INCREMENT");
const subjectAction = new Subject<number>();
const customAction = new Observable<P>(observer => { /* ... */});
const timerAction = Observable.interval(1000);
```

Dispatching actions
----

An action is dispatched, whenever the Observable emits a value. When using a `Subject` or the `Action` class, just call the `.next()` function and pass the payload as argument:

```typescript
incrementAction.next();
namedAction.next(10);
```

Dispatching an action will not change the state, if there are no reducers assigned for that action. See the Section on the `.addReducer` function in [Store](store) and [Reducers](Reducer) for more info.
