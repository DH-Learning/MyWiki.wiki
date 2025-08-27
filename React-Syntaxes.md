# Redux:

## Vanilla Redux
1. Install Redux and React-Redux
`npm install redux react-redux`

2. Create a Reducer  
counterReducer.js
```
const initialState = { value: 0 };

function counterReducer(state = initialState, action) {
  switch (action.type) {
    case 'INCREMENT':
      return { ...state, value: state.value + 1 };
    case 'DECREMENT':
      return { ...state, value: state.value - 1 };
    case 'INCREMENT_BY_AMOUNT':
      return { ...state, value: state.value + action.payload };
    default:
      return state;
  }
}

export default counterReducer;
```
3. Create a Store  
store.js
```
import { createStore, combineReducers } from 'redux';
import counterReducer from './counterReducer';

const rootReducer = combineReducers({
  counter: counterReducer, // you can add more reducers here
});

const store = createStore(rootReducer);

export default store;

```
4. Provide Store to React App  
// index.js (or main.jsx)
```
import React from 'react';
import ReactDOM from 'react-dom/client';
import { Provider } from 'react-redux';
import store from './store';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

5. Create Action Creators  
// counterActions.js
```
// counterActions.js
export const increment = () => ({ type: 'INCREMENT' });
export const decrement = () => ({ type: 'DECREMENT' });
export const incrementByAmount = (amount) => ({
  type: 'INCREMENT_BY_AMOUNT',
  payload: amount,
});
```

6. Use Redux in Components  
// Counter.js
```
import React from 'react';
import { useSelector, useDispatch } from 'react-redux';
import { increment, decrement, incrementByAmount } from './counterActions';

export default function Counter() {
  const count = useSelector((state) => state.counter.value);
  const dispatch = useDispatch();

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => dispatch(increment())}>+1</button>
      <button onClick={() => dispatch(decrement())}>-1</button>
      <button onClick={() => dispatch(incrementByAmount(5))}>+5</button>
    </div>
  );
}
```


## RTK
RTK install: npm install @reduxjs/toolkit react-redux
1. Create Store  
Store.js
```
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from './counterSlice'; // example slice

const store = configureStore({
  reducer: {
    counter: counterReducer, // you can add more reducers here
  },
});

export default store;
```

2. Create a Slice (Reducer + Actions)  
CounterSlice.js
```
import { createSlice } from '@reduxjs/toolkit';

const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: (state) => { state.value += 1 },
    decrement: (state) => { state.value -= 1 },
    incrementByAmount: (state, action) => { state.value += action.payload }
  },
});

export const { increment, decrement, incrementByAmount } = counterSlice.actions;
export default counterSlice.reducer;
```

3. Provide the Store to React App  
App.js
```
import React from 'react';
import ReactDOM from 'react-dom/client';
import { Provider } from 'react-redux';
import store from './store';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

4. Use Redux State and Dispatch in Components  
// Counter.js
```
import React from 'react';
import { useSelector, useDispatch } from 'react-redux';
import { increment, decrement, incrementByAmount } from './counterSlice';

export default function Counter() {
  const count = useSelector((state) => state.counter.value); // access state
  const dispatch = useDispatch(); // dispatch actions

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => dispatch(increment())}>+1</button>
      <button onClick={() => dispatch(decrement())}>-1</button>
      <button onClick={() => dispatch(incrementByAmount(5))}>+5</button>
    </div>
  );
}
```

### TLDR:
* configureStore → create store

* createSlice → reducer + actions

* Provider → wrap app with store

* useSelector → read state

* useDispatch → trigger actions


# Saga
1. Install Redux-Saga
`npm install redux-saga`

2. Create Reducer

// counterReducer.js
```
const initialState = { value: 0 };

function counterReducer(state = initialState, action) {
  switch (action.type) {
    case 'INCREMENT':
      return { ...state, value: state.value + 1 };
    case 'DECREMENT':
      return { ...state, value: state.value - 1 };
    case 'INCREMENT_BY_AMOUNT':
      return { ...state, value: state.value + action.payload };
    default:
      return state;
  }
}

export default counterReducer;
```
3. Create Actions

// counterActions.js
```
export const increment = () => ({ type: 'INCREMENT' });
export const decrement = () => ({ type: 'DECREMENT' });

// Action that triggers saga
export const asyncIncrement = () => ({ type: 'ASYNC_INCREMENT' });

// Action saga will dispatch after delay
export const incrementByAmount = (amount) => ({
  type: 'INCREMENT_BY_AMOUNT',
  payload: amount,
});
```

4. Create Saga

// counterSaga.js
```
import { put, takeEvery, delay } from 'redux-saga/effects';
import { incrementByAmount } from './counterActions';

// worker saga: does the async work
function* handleAsyncIncrement() {
  yield delay(1000); // simulate async work (like API call)
  yield put(incrementByAmount(1)); // dispatch INCREMENT_BY_AMOUNT
}

// watcher saga: watches for actions
export default function* counterSaga() {
  yield takeEvery('ASYNC_INCREMENT', handleAsyncIncrement);
}
```
5. Setup Store with Saga Middleware
// store.js
```
import { createStore, applyMiddleware, combineReducers } from 'redux';
import createSagaMiddleware from 'redux-saga';
import counterReducer from './counterReducer';
import counterSaga from './counterSaga';

// create saga middleware
const sagaMiddleware = createSagaMiddleware();

const rootReducer = combineReducers({
  counter: counterReducer,
});

const store = createStore(
  rootReducer,
  applyMiddleware(sagaMiddleware) // add saga middleware
);

// run saga
sagaMiddleware.run(counterSaga);

export default store;

```
6. Provide Store to React
// index.js
```
import React from 'react';
import ReactDOM from 'react-dom/client';
import { Provider } from 'react-redux';
import store from './store';
import App from './App';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

7. Use in Component
```
// Counter.js
import React from 'react';
import { useSelector, useDispatch } from 'react-redux';
import { increment, decrement, asyncIncrement } from './counterActions';

export default function Counter() {
  const count = useSelector((state) => state.counter.value);
  const dispatch = useDispatch();

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => dispatch(increment())}>+1</button>
      <button onClick={() => dispatch(decrement())}>-1</button>
      <button onClick={() => dispatch(asyncIncrement())}>+1 (Async Saga)</button>
    </div>
  );
}
```