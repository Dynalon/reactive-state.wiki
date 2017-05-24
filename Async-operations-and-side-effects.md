Motivation
----

We use reducers to modify our state and reducers must be _pure_ functions which are side-effect free. Webapplications are however subject to quite some side effects (http requests, user inputs, etc.). We therefore need a way to handle asynchronous operations and side effects in a clean way.

In Redux-land, several approaches exist to handle async operations (i.e. ActionCreators) that often require custom libraries/middlewares to be handled properly (examples of such libraries are [redux-thunk](https://github.com/gaearon/redux-thunk) or [redux-saga](https://github.com/redux-saga/redux-saga)). For Angular applications, the [ngrx effects](https://github.com/ngrx/effects) library introduces the concept of `Effects` to handle asynchronous operations.

Side effects in Reactive-State
----

Since Reactive-State builds on top RxJS - which is a library that makes it easy to combine and chain asynchronous operations - handling side effects is really easy with Reactive-State, and no special middlewares or additional libraries are required.

We just use the multitude of available operators in RxJS to map our Actions (which are Observables/Subjects) to perform any asynchronous operations, like HTTP requests. The resulting observable can be used as an Action and directly be used in the `.addReducer()` function of a Store:

```typescript
interface AppState {
    myIpAddress: string;
}

const store: Store<AppState> = Store.create({ myIpAddress: "" });

const getIpAddress = new Action<void>();

const getIpAddressEffect = getIpAddress
    .switchMap(() => fetch("http://ip.jsontest.com"))
    .switchMap(response => response.json())
    .map(dto => dto.ip);

const ipAddressReducer: Reducer<AppState, string> =
    (state, ip) => ({ ...state, myIpAddress: ip });

store.addReducer(getIpAddressEffect, ipAddressReducer);

store.select(state => state)
    .filter(state => state.myIpAddress.length > 0)
    .subscribe(state => console.log("My IP address is: ", state.myIpAddress));

// dispatch the action, thus triggering the HTTP request
getIpAddress.next();

// output: "My IP address is: 1.2.3.4"

```

