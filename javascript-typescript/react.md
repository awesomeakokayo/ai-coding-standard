# React — AI Coding Guide

> Load with [`typescript.md`](typescript.md). For Next.js also load [`nextjs.md`](nextjs.md).

## Version traps
- Check the React major version. **React 19** adds Actions, `useActionState`, `useOptimistic`, `use`, `ref` as a prop (no `forwardRef` needed) and the React Compiler (which reduces the need for manual `useMemo`/`useCallback`). Don't write class components in new code unless the codebase uses them.
- Check the build tool (Vite, Next.js, Remix/React Router, CRA legacy). Don't suggest `create-react-app` for new projects.

## Components
- Write function components with typed props. Each component should do one job. Split once a component mixes data fetching, complex state and large markup.
- Keep components **presentational where possible**. Move logic into custom hooks (`useOrders`) and pure functions.
- Use stable keys from data IDs, **never the array index** for lists that can reorder, insert or delete.
- Use composition (children, slots) rather than deep prop drilling or huge prop lists. Use Context for truly app-wide state, not as a general store.
- Reuse the project's design system and UI kit (shadcn/ui, MUI, Chakra, custom). Don't hand-build a new button, modal or input when one exists.
- Accessibility: semantic HTML (`button`, not a clickable `div`), labels for inputs, `alt` text, keyboard focus management in modals, and sufficient contrast.

## State and effects
- **Don't store derived state.** Compute it during render (`const total = items.reduce(...)`).
- **`useEffect` is for synchronizing with external systems** (subscriptions, the DOM, non-React widgets), not for transforming data or responding to events. Handle events in event handlers.
- Every effect has correct dependencies (follow `react-hooks/exhaustive-deps`) and a cleanup when it subscribes, sets timers or fetches (use `AbortController`).
- Use the server-state library the project uses (TanStack Query, SWR, RTK Query, framework loaders) for fetching, rather than ad-hoc `useEffect` + `useState` fetching with no cache, race or error handling.
- Use local state first, then lift state up, and add a global store (Zustand, Redux Toolkit, Jotai) only when the project already uses it or the need is real.
- Treat state as immutable. Never mutate arrays or objects in state.

## Performance
- Measure before memoizing. Use `React.memo`/`useMemo`/`useCallback` only for demonstrated hot spots or referential-stability needs (the React Compiler may handle this).
- Virtualize long lists. Lazy-load heavy routes and components.

## Forms
- Use the project's form library (React Hook Form, Formik, or native Actions in React 19) with schema validation that is shared with the server where possible.
- Always render loading, error, empty and success states.

## Security
- Avoid `dangerouslySetInnerHTML`. If it's required, sanitize with DOMPurify. Never put secrets in client code.

## Testing
- Use React Testing Library: query by role or label, simulate user events (`@testing-library/user-event`), and assert visible behaviour. Mock the network with MSW.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| `useEffect(() => setFiltered(items.filter(...)), [items])` | `const filtered = items.filter(...)` |
| Fetch in `useEffect` without cleanup, error or loading states | The query library, or a full state machine + `AbortController` |
| `key={index}` on dynamic lists | `key={item.id}` |
| A 500-line component | Extract hooks and subcomponents |
| `useMemo`/`useCallback` wrapped around everything | Only where it's measured or needed |
| `<div onClick>` as a button | `<button type="button">` |
| A new custom Modal when the design system has one | Reuse it |
