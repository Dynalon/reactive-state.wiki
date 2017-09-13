The `Store` is the main class that holds our state. The state is a single, plain object graph that holds all of an applications state. Just as Redux has only a single store, with Reactive-State we only have a singe *root* store. Although we create store *slices* to point to subgraphs of the state, each slice is linked to the root store and must not be seen as a separate store (so we do not have a multi-store approach as in Flux).

Creating the root store
----

```typescript
const initialState = {
    counter: 0,
    todos: [
        { id: 0, description: "Walk the dog", done: false },
        { id: 1, description: "Do Homework", done: false }
    ]
};

const rootStore = Store.create(initialState);

rootStore.select(state => state).subscribe(state => console.log("STATE CHANGED: ", state));
```

Adding Action/Reducer pairs
----
```typescript
const incrementAction = new Action<number>("INCREMENT");
const incrementReducer = (state, payload) => ({ ...state, counter: state.counter + payload });
store.addReducer(incrementAction, incrementReducer);

store.select(state => state.counter).subscribe(counter => console.log("counter is ", counter));
// console.log: counter is 0

incrementAction.next(1);
// console.log: counter is 1

incrementAction.next(2);
// console.log: counter is 2

```
Creating slices
----
Slices point to a specific sub graph of the root state and can be used to modularize your application and the reducers (see section [Slicing the state](Slicing-the-State) for more detailed information):

```typescript
const counterStore: Store<number> = rootStore.createSlice("counter"); // not a magic string, invalid keys will result in compiler errors!

const incrementAction = new Action<number>();
const incrementReducer: Reducer<number, number> = (state, payload) => state + payload;

counterStore.select(state => state).subscribe(counter => console.log("counter is ", counter);
// console.log: counter is 0

incrementAction.next(1);
// console.log: counter is 1

incrementAction.next(2);
// console.log: counter is 3
```

Destroying
----
When calling `.destroy()` on a store, all subscriptions to `.select()`ed properties are unsubscribed and the stores `.destroyed` property (of type Observable) is emitting and completes. This will also destroy all sub-slices created *from that slice* and thus unsubscribes all subscriptions on any created sub-slice!

```typescript
const counterStore = rootStore.createSlice("counter");

const subscription = counterStore.select(state => state).subscribe(counter => console.log("counter is ", counter);
subscription.add(() => console.log("subscription is unsubscribed!");

counterStore.destroy();
// console.log: subscription is unsubscribed!
```

A nice way of using `destroy()` function is to call it in the clean/destroy handler of a component to get rid of all subscriptions made to this slice (`ngOnDestroy` in Angular or `componentWillUnmount` in React). That way you do not need to track every single subscription to that slice, as all subscriptions will automatically be unsubscribed.