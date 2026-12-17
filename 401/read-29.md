# Read 29 — Advanced State with Reducers

## Extracting State Logic into a Reducer

1. A reducer organizes complex state updates in one place instead of spreading the logic across multiple event handlers.

2. Actions are objects that describe what happened or what change is requested. They typically include a type and may include additional data.

3. With useState, we specify the next state directly or through an updater function. With useReducer, we dispatch an action and the reducer calculates the next state.

4. The name comes from JavaScript's array reduce() method, which combines values into an accumulated result. A React reducer combines the current state and an action to produce the next state.

5. We should consider switching to useReducer when state updates become complex, involve related values, or require many different actions.

## Why This Matters

State holds the information. Actions describe what happened. Reducers determine how state changes.

## References

- https://react.dev/learn/extracting-state-logic-into-a-reducer
- https://react.dev/reference/react/useReducer