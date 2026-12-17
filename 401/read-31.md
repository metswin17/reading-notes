# Read 31 — Context API

## Choosing the State Structure

The five principles for structuring state are:

1. Group related state.
2. Avoid contradictions in state.
3. Avoid redundant state.
4. Avoid duplication in state.
5. Avoid deeply nested state.

## Passing State Deeply with Context

1. Context solves the problem of prop drilling by allowing components to access shared information without passing props through every intermediate component.

2. Before using context, consider passing props directly or extracting components and passing JSX as children.

3. The useReducer hook complements useContext when managing complex application state.

## Why This Matters

Context allows us to share information such as authentication, user preferences, and application settings across multiple components without unnecessary prop drilling.

## References

- https://react.dev/learn/choosing-the-state-structure
- https://react.dev/learn/passing-data-deeply-with-context