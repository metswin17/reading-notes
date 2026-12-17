# Read 28 — Component Lifecycle and useEffect

## useEffect Hook

1. The main purpose of useEffect is to synchronize React components with external systems, such as APIs, timers, servers, and browser events.

2. An effect runs after React commits the component and can run again when its specified dependencies change. It can access component state and props.

3. The return value can be a cleanup function. React calls it before rerunning the effect with changed dependencies and when the component unmounts. This helps prevent memory leaks and unwanted behavior.

## Remember the Difference

- useState stores and updates component data.
- useEffect synchronizes with systems outside React.

## Why This Matters

Understanding useEffect helps us manage external behavior and resources throughout a component's lifecycle.

## Reference

https://react.dev/reference/react/useEffect