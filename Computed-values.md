Various approaches exist to compute values automatically by deducing from the state (for example, the [MobX library](https://github.com/mobxjs/mobx) or [Reselect](https://github.com/reactjs/reselect)). As with [async operations](Async-operations-and-side-effects) we won't need an additional library in Reactive-State as RxJS provides us with everything needed to create computed values (observable values are the core of RxJS and already form the basis of Reactive-State).

The following example shows a simple pattern on how to create computed values, that are auto-updated whenever the state changes.

```typescript
interface Todo {
    id: number;
    title: string;
    done: boolean;
}

interface TodoState {
    todos: Todo[];
}

const store: Store<TodoState> = Store.create({
    todos: [
        {
            id: 0,
            title: "Walk the dog",
            done: false
        },
        {
            id: 1,
            title: "Homework",
            done: false
        },
        {
            id: 2,
            title: "Do laundry",
            done: false
        }
    ]
});

const markTodoAsDone = new Action<number>();
const markTodoAsDoneReducer: Reducer<Todo[], number> = (state, id) => {
    let todo = state.filter(t => t.id === id)[0];
    todo = { ...todo, done: true };
    return [...state.filter(t => t.id !== id), todo];
};

const todoStore = store.createSlice<Todo[]>("todos");
todoStore.addReducer(markTodoAsDone, markTodoAsDoneReducer);

const todos = todoStore.select(s => s)
    // only update when the todo list has changed
    .distinctUntilChanged();

// create an auto computed observables using RxJS basic operators

const openTodos: Observable<number> = todos.map(todos => todos.filter(t => t.done == false).length);
const completedTodos: Observable<number> = todos.map(todos => todos.filter(t => t.done == true).length);

// whenever the number of open and completed todos changes, log a message
Observable.zip(openTodos, completedTodos)
    .subscribe(([open, completed]) => console.log(`I have ${open} open todos and ${completed} completed todos`));

// output: I have 3 open todos and 0 completed todos

markTodoAsDone.next(0);
// output: I have 2 open todos and 1 completed todos
markTodoAsDone.next(1);
// output: I have 1 open todos and 2 completed todos
markTodoAsDone.next(2);
// output: I have 0 open todos and 3 completed todos

```

