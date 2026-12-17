# Read 27 — useState Hook

## Thinking in React

The five steps are:

1. Break the UI into a component hierarchy.
2. Build a static version of the application.
3. Identify the minimum state needed.
4. Determine where the state should live.
5. Add inverse data flow so child components can request state updates.

## State: A Component's Memory

1. Local variables do not persist between renders, and changing them does not trigger a re-render.
2. useState accepts an initial state value and returns the current state and a function for updating it.
3. Components can share state by lifting it to their closest common parent and passing data and update functions through props.

## Why This Matters

State allows React components to remember information and update the interface when users interact with an application.

## References

- https://react.dev/learn/thinking-in-react
- https://react.dev/learn/state-a-components-memory