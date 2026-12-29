# React interview questions

Basic and advanced React questions for senior and lead frontend interviews, written for React 19 with TypeScript.
Each question has a short answer in plain words and a small code example. Where it helps, an **Angular equivalent** line maps the idea to Angular.

How to use it: read the question, answer it out loud in under a minute, then check the answer and the code.

## Table of contents

- [Basic](#basic)
  1. [What is JSX, and what does it compile to?](#1-what-is-jsx-and-what-does-it-compile-to)
  2. [What are components and props?](#2-what-are-components-and-props)
  3. [How does state work with `useState`, and when do you use the updater form?](#3-how-does-state-work-with-usestate-and-when-do-you-use-the-updater-form)
  4. [What are the rules of hooks, and why do they exist?](#4-what-are-the-rules-of-hooks-and-why-do-they-exist)
  5. [What is `useEffect` for, and how does cleanup work?](#5-what-is-useeffect-for-and-how-does-cleanup-work)
  6. [Why does my effect run twice in development?](#6-why-does-my-effect-run-twice-in-development)
  7. [Why do lists need a `key`, and why is the array index a bad key?](#7-why-do-lists-need-a-key-and-why-is-the-array-index-a-bad-key)
  8. [How do you render things conditionally?](#8-how-do-you-render-things-conditionally)
  9. [How does event handling work in React?](#9-how-does-event-handling-work-in-react)
  10. [What is the difference between controlled and uncontrolled inputs?](#10-what-is-the-difference-between-controlled-and-uncontrolled-inputs)
  11. [What does "lifting state up" mean?](#11-what-does-lifting-state-up-mean)
  12. [What is context, and when should you use it?](#12-what-is-context-and-when-should-you-use-it)
  13. [What is `useRef` used for, and how do refs work in React 19?](#13-what-is-useref-used-for-and-how-do-refs-work-in-react-19)
  14. [What is composition, and why is it preferred over inheritance?](#14-what-is-composition-and-why-is-it-preferred-over-inheritance)
  15. [How does client-side routing work with React Router?](#15-how-does-client-side-routing-work-with-react-router)
  16. [How do you build a protected route?](#16-how-do-you-build-a-protected-route)
  17. [How do you fetch data in a component, and handle loading and errors?](#17-how-do-you-fetch-data-in-a-component-and-handle-loading-and-errors)
  18. [When do you NOT need an effect?](#18-when-do-you-not-need-an-effect)
- [Advanced](#advanced)
  1. [What are the virtual DOM and reconciliation?](#1-what-are-the-virtual-dom-and-reconciliation)
  2. [What triggers a re-render, and what does not?](#2-what-triggers-a-re-render-and-what-does-not)
  3. [What do `React.memo`, `useMemo` and `useCallback` do, and when should you NOT use them?](#3-what-do-reactmemo-usememo-and-usecallback-do-and-when-should-you-not-use-them)
  4. [When do you choose `useReducer` over `useState`?](#4-when-do-you-choose-usereducer-over-usestate)
  5. [What is a custom hook, and what makes a good one?](#5-what-is-a-custom-hook-and-what-makes-a-good-one)
  6. [How do `Suspense` and `lazy` work?](#6-how-do-suspense-and-lazy-work)
  7. [What is an error boundary, and what does it not catch?](#7-what-is-an-error-boundary-and-what-does-it-not-catch)
  8. [What are concurrent features like `useTransition` and `useDeferredValue`?](#8-what-are-concurrent-features-like-usetransition-and-usedeferredvalue)
  9. [What are Actions and `useActionState` in React 19?](#9-what-are-actions-and-useactionstate-in-react-19)
  10. [What does `useOptimistic` do?](#10-what-does-useoptimistic-do)
  11. [What is the `use` API?](#11-what-is-the-use-api)
  12. [What are Server Components vs Client Components?](#12-what-are-server-components-vs-client-components)
  13. [How do you find and fix a performance problem?](#13-how-do-you-find-and-fix-a-performance-problem)
  14. [How do you choose a state management approach?](#14-how-do-you-choose-a-state-management-approach)
  15. [How do you test components with React Testing Library?](#15-how-do-you-test-components-with-react-testing-library)
  16. [How do micro-frontends with Module Federation work in React?](#16-how-do-micro-frontends-with-module-federation-work-in-react)
  17. [How do you make a React app accessible?](#17-how-do-you-make-a-react-app-accessible)
  18. [What problems do stale closures cause, and how do you fix them?](#18-what-problems-do-stale-closures-cause-and-how-do-you-fix-them)

## Basic

### 1. What is JSX, and what does it compile to?

JSX is a syntax that lets you write markup inside TypeScript. The compiler turns each tag into a function call (with the modern JSX transform, `jsx()` from `react/jsx-runtime`) that returns a plain object describing the UI. Because it is just JavaScript, you use `{}` to embed any expression, `className` instead of `class`, and camelCase event names like `onClick`.

```tsx
const name = 'Ada';
const isAdmin = true;

export function Greeting() {
  return (
    <h1 className="text-xl">
      Hello, {name} {isAdmin && <span>(admin)</span>}
    </h1>
  );
}
```

> **Angular equivalent:** an Angular template, but JSX is compiled to JavaScript calls, not to a separate template language.

### 2. What are components and props?

A component is a function that takes props (read-only input) and returns JSX. Props flow one way, from parent to child, and a child must never change its props. With TypeScript you describe props with a type, and `children` is just another prop.

```tsx
type ButtonProps = {
  variant?: 'primary' | 'secondary';
  onClick: () => void;
  children: React.ReactNode;
};

export function Button({ variant = 'primary', onClick, children }: ButtonProps) {
  return (
    <button className={variant === 'primary' ? 'bg-indigo-600 text-white' : 'bg-slate-200'} onClick={onClick}>
      {children}
    </button>
  );
}

// <Button onClick={save}>Save</Button>
```

> **Angular equivalent:** `input()` for props and `<ng-content>` for `children`.

### 3. How does state work with `useState`, and when do you use the updater form?

`useState` gives a component a value that survives re-renders, plus a setter that schedules a re-render. State updates are batched and the new value is only visible on the next render, so when the next value depends on the previous one, pass a function to the setter. Never mutate state objects or arrays; create new ones.

```tsx
import { useState } from 'react';

export function Counter() {
  const [count, setCount] = useState(0);

  function addThree() {
    // Each call receives the latest value, so this adds 3.
    setCount((c) => c + 1);
    setCount((c) => c + 1);
    setCount((c) => c + 1);
  }

  return <button onClick={addThree}>Count: {count}</button>;
}
```

> **Angular equivalent:** `signal()` with `.set()` and `.update(c => c + 1)`.

### 4. What are the rules of hooks, and why do they exist?

Call hooks only at the top level of a component or a custom hook, never inside conditions, loops or nested functions, and only from React functions. React identifies each hook by the order of the calls, so the order must be the same on every render. The ESLint plugin `eslint-plugin-react-hooks` enforces these rules.

```tsx
// ❌ Wrong: hook inside a condition changes the call order
function Profile({ userId }: { userId?: string }) {
  if (!userId) return null;
  const [tab, setTab] = useState('posts'); // breaks when userId toggles
  // ...
}

// ✅ Right: hooks first, then conditions
function ProfileFixed({ userId }: { userId?: string }) {
  const [tab, setTab] = useState('posts');
  if (!userId) return null;
  return <Tabs value={tab} onChange={setTab} />;
}
```

### 5. What is `useEffect` for, and how does cleanup work?

`useEffect` synchronises a component with something outside React: a subscription, a timer, a WebSocket, a browser API. It runs after the render is committed, and re-runs when a value in the dependency array changes. The function you return is the cleanup: React runs it before the effect runs again and when the component unmounts.

```tsx
import { useEffect, useState } from 'react';

export function Clock() {
  const [now, setNow] = useState(() => new Date());

  useEffect(() => {
    const id = setInterval(() => setNow(new Date()), 1000);
    return () => clearInterval(id); // cleanup: no leaked timers
  }, []); // [] = run once after mount

  return <p>{now.toLocaleTimeString()}</p>;
}
```

> **Angular equivalent:** `ngOnInit` + `ngOnDestroy`, or `DestroyRef.onDestroy()`; for reacting to signals, `effect()` with `onCleanup`.

### 6. Why does my effect run twice in development?

In development, `<StrictMode>` mounts each component, unmounts it and mounts it again, to check that your effects clean up correctly. If something breaks when it runs twice (two subscriptions, two connections), the cleanup is missing. This does not happen in production builds.

```tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { App } from './App';

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);

// Effect that is safe to run twice:
useEffect(() => {
  const socket = new WebSocket(url);
  return () => socket.close();
}, [url]);
```

### 7. Why do lists need a `key`, and why is the array index a bad key?

`key` tells React which item is which between renders, so it can keep the right state and DOM node for each item when the list is reordered, filtered or added to. Use a stable, unique ID from your data. An index changes when items move, so state (like an input's text) can end up attached to the wrong row.

```tsx
type Todo = { id: number; title: string };

export function TodoList({ todos }: { todos: Todo[] }) {
  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>{todo.title}</li>
      ))}
    </ul>
  );
}
```

> **Angular equivalent:** `track todo.id` in `@for`.

### 8. How do you render things conditionally?

Use plain JavaScript: an early `return`, the ternary operator, or `&&`. Be careful with `&&` and numbers: `{count && <Badge />}` renders `0` when the count is zero, so compare explicitly. Returning `null` renders nothing.

```tsx
export function Inbox({ count, loading }: { count: number; loading: boolean }) {
  if (loading) return <p>Loading…</p>;

  return (
    <div>
      {count > 0 ? <span>{count} new</span> : <span>No new mail</span>}
      {count > 0 && <button>Mark all read</button>}
    </div>
  );
}
```

> **Angular equivalent:** `@if (...) { } @else { }`.

### 9. How does event handling work in React?

You pass a function (not a call) to props like `onClick` or `onChange`. React gives your handler a synthetic event that wraps the native one and behaves the same across browsers. Call `e.preventDefault()` to stop default behaviour such as a form submit reloading the page.

```tsx
export function SearchBox({ onSearch }: { onSearch: (q: string) => void }) {
  function handleSubmit(e: React.FormEvent<HTMLFormElement>) {
    e.preventDefault();
    const data = new FormData(e.currentTarget);
    onSearch(String(data.get('q') ?? ''));
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="q" aria-label="Search" />
      <button type="submit">Search</button>
    </form>
  );
}
```

### 10. What is the difference between controlled and uncontrolled inputs?

In a controlled input, React state is the single source of truth: you pass `value` and update it in `onChange`. That makes validation and formatting on every keystroke easy. In an uncontrolled input, the DOM keeps the value; you give a `defaultValue` and read it on submit (with `FormData` or a ref), which is simpler and re-renders less.

```tsx
import { useState } from 'react';

// Controlled
export function EmailField() {
  const [email, setEmail] = useState('');
  const invalid = email.length > 0 && !email.includes('@');
  return (
    <>
      <input value={email} onChange={(e) => setEmail(e.target.value)} />
      {invalid && <p className="text-red-600">Enter a valid email</p>}
    </>
  );
}

// Uncontrolled
export function NameForm() {
  return (
    <form onSubmit={(e) => { e.preventDefault(); console.log(new FormData(e.currentTarget).get('name')); }}>
      <input name="name" defaultValue="Guest" />
      <button>Save</button>
    </form>
  );
}
```

> **Angular equivalent:** controlled ≈ reactive forms / `[(ngModel)]`; uncontrolled ≈ reading the native element value.

### 11. What does "lifting state up" mean?

When two siblings need the same data, move the state to their closest common parent and pass it down as props, with a callback to change it. This keeps one source of truth instead of two copies that drift apart. If the state has to travel through many layers, consider context or composition instead.

```tsx
import { useState } from 'react';

export function TemperaturePage() {
  const [celsius, setCelsius] = useState(20);
  return (
    <>
      <CelsiusInput value={celsius} onChange={setCelsius} />
      <FahrenheitView celsius={celsius} />
    </>
  );
}

function CelsiusInput({ value, onChange }: { value: number; onChange: (v: number) => void }) {
  return <input type="number" value={value} onChange={(e) => onChange(Number(e.target.value))} />;
}

function FahrenheitView({ celsius }: { celsius: number }) {
  return <p>{(celsius * 9) / 5 + 32} °F</p>;
}
```

> **Angular equivalent:** parent owns the state and passes it with `input()`, child emits changes with `output()` (or uses `model()`).

### 12. What is context, and when should you use it?

Context passes a value to a whole subtree without threading props through every level, which is good for things like theme, current user or locale. Every component that reads the context re-renders when its value changes, so keep the value stable and don't use one big context for fast-changing data. In React 19 you can render `<MyContext value={...}>` directly; `<MyContext.Provider>` still works.

```tsx
import { createContext, useContext, useState } from 'react';

type Theme = 'light' | 'dark';
const ThemeContext = createContext<Theme>('light');

export function App() {
  const [theme, setTheme] = useState<Theme>('dark');
  return (
    <ThemeContext value={theme}>
      <Toolbar />
      <button onClick={() => setTheme(theme === 'dark' ? 'light' : 'dark')}>Toggle</button>
    </ThemeContext>
  );
}

function Toolbar() {
  const theme = useContext(ThemeContext);
  return <div className={theme === 'dark' ? 'bg-slate-900 text-white' : 'bg-white'}>Toolbar</div>;
}
```

> **Angular equivalent:** a service provided at a component or root level and read with `inject()`.

### 13. What is `useRef` used for, and how do refs work in React 19?

`useRef` returns a mutable box (`ref.current`) that survives re-renders without causing one. Use it to hold a DOM element, or any value you need between renders but don't show, like a timer ID. In React 19, function components can receive `ref` as a normal prop, so `forwardRef` is no longer needed for new code.

```tsx
import { useRef } from 'react';

// React 19: ref is a regular prop
function TextInput({ ref, ...props }: React.ComponentProps<'input'>) {
  return <input ref={ref} className="border rounded px-2" {...props} />;
}

export function SearchBar() {
  const inputRef = useRef<HTMLInputElement>(null);
  return (
    <>
      <TextInput ref={inputRef} placeholder="Search" />
      <button onClick={() => inputRef.current?.focus()}>Focus</button>
    </>
  );
}
```

> **Angular equivalent:** `viewChild<ElementRef>('input')` for DOM access; a plain class field for non-rendered values.

### 14. What is composition, and why is it preferred over inheritance?

React builds UIs by putting components inside other components, passing JSX through `children` or other props (often called "slots"). This covers almost every case where other frameworks use inheritance, and it also avoids prop drilling, because the parent can render the deep child directly. React has no component inheritance model.

```tsx
type CardProps = { title: React.ReactNode; actions?: React.ReactNode; children: React.ReactNode };

export function Card({ title, actions, children }: CardProps) {
  return (
    <section className="rounded-xl bg-white p-6 shadow">
      <header className="flex justify-between">
        <h2>{title}</h2>
        {actions}
      </header>
      {children}
    </section>
  );
}

// <Card title="Users" actions={<button>Add</button>}><UserTable /></Card>
```

> **Angular equivalent:** content projection with `<ng-content select="...">`.

### 15. How does client-side routing work with React Router?

React Router maps URL paths to components without a full page reload. You define routes (here with `createBrowserRouter`), render matched children with `<Outlet />`, link with `<Link>`, read URL params with `useParams`, and navigate in code with `useNavigate`. Nested routes share layouts.

```tsx
import { createBrowserRouter, RouterProvider, Link, Outlet, useParams } from 'react-router-dom';

function Layout() {
  return (
    <>
      <nav><Link to="/">Home</Link> <Link to="/users/1">User 1</Link></nav>
      <Outlet />
    </>
  );
}

function UserPage() {
  const { id } = useParams<{ id: string }>();
  return <h1>User {id}</h1>;
}

const router = createBrowserRouter([
  {
    path: '/',
    element: <Layout />,
    children: [
      { index: true, element: <h1>Home</h1> },
      { path: 'users/:id', element: <UserPage /> },
    ],
  },
]);

export const App = () => <RouterProvider router={router} />;
```

> **Angular equivalent:** `provideRouter(routes)`, `<router-outlet>`, `routerLink`, and route params via `ActivatedRoute` or `withComponentInputBinding()`.

### 16. How do you build a protected route?

Wrap the private routes in a guard component that checks auth and either renders `<Outlet />` or redirects with `<Navigate>`. Save the page the user wanted in navigation state so you can send them back after login. This only protects the UI; the server must still check permissions on every API call.

```tsx
import { Navigate, Outlet, useLocation } from 'react-router-dom';
import { useAuth } from './auth';

export function RequireAuth() {
  const { user } = useAuth();
  const location = useLocation();

  if (!user) {
    return <Navigate to="/login" replace state={{ from: location }} />;
  }
  return <Outlet />;
}

// Routes:
// { element: <RequireAuth />, children: [{ path: 'dashboard', element: <Dashboard /> }] }
```

> **Angular equivalent:** a functional `CanActivateFn` guard that returns `true` or a `UrlTree` to `/login`.

### 17. How do you fetch data in a component, and handle loading and errors?

Keep three pieces of state (data, loading, error), start the request in an effect, and cancel it in the cleanup with an `AbortController` so a slow old response can't overwrite a newer one. Check `res.ok`, because `fetch` only rejects on network errors. In real apps a library like TanStack Query adds caching, retries and deduplication; in frameworks, data often loads on the server.

```tsx
import { useEffect, useState } from 'react';

type User = { id: number; name: string };

export function Users() {
  const [users, setUsers] = useState<User[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();
    fetch('https://jsonplaceholder.typicode.com/users', { signal: controller.signal })
      .then((res) => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json() as Promise<User[]>;
      })
      .then(setUsers)
      .catch((e: Error) => { if (e.name !== 'AbortError') setError(e.message); })
      .finally(() => setLoading(false));
    return () => controller.abort();
  }, []);

  if (loading) return <p>Loading…</p>;
  if (error) return <p className="text-red-600">{error}</p>;
  return <ul>{users.map((u) => <li key={u.id}>{u.name}</li>)}</ul>;
}
```

> **Angular equivalent:** `HttpClient` with an `async` pipe or `toSignal()`, or `httpResource()`.

### 18. When do you NOT need an effect?

You don't need an effect to compute values from props or state; calculate them during render. You don't need one to react to a user event; do the work in the event handler. Effects that copy state into other state cause extra renders and bugs, so keep effects for syncing with external systems.

```tsx
// ❌ Extra state + effect
const [fullName, setFullName] = useState('');
useEffect(() => setFullName(`${first} ${last}`), [first, last]);

// ✅ Derive during render
const fullName = `${first} ${last}`;

// ✅ Event-driven work belongs in the handler
function handleBuy() {
  addToCart(product);
  showToast(`Added ${product.name}`);
}
```

> **Angular equivalent:** use `computed()` for derived values instead of an `effect()` that sets another signal.

## Advanced

### 1. What are the virtual DOM and reconciliation?

When state changes, React calls your components again to get a new tree of elements (the "virtual DOM"), compares it with the previous tree, and applies only the differences to the real DOM. This diffing is called reconciliation. It relies on two rules: elements of a different type produce a different subtree (the old one is unmounted), and `key` identifies children in a list.

```tsx
// Changing the element type resets state of everything below it:
{isEditing ? <form><Editor /></form> : <div><Editor /></div>}
// <Editor> remounts because its parent changed from <div> to <form>.

// A changing key forces a fresh component (a common "reset" trick):
<ProfileForm key={userId} userId={userId} />
```

> **Angular equivalent:** Angular has no virtual DOM; its compiler generates code that updates bindings directly during change detection.

### 2. What triggers a re-render, and what does not?

A component re-renders when its state changes, when its parent re-renders, or when a context it reads changes. Changing a ref or a normal variable does not re-render. Setting state to the same value (by `Object.is`) is skipped. A re-render means "call the function again"; the DOM changes only if the output differs.

```tsx
export function Parent() {
  const [count, setCount] = useState(0);
  return (
    <>
      <button onClick={() => setCount(count + 1)}>+1</button>
      {/* Re-renders on every click, even though it has no props: */}
      <StaticChild />
    </>
  );
}

function StaticChild() {
  console.log('render');
  return <p>I never change</p>;
}
```

### 3. What do `React.memo`, `useMemo` and `useCallback` do, and when should you NOT use them?

`memo` skips re-rendering a component when its props are shallowly equal. `useMemo` caches a computed value and `useCallback` caches a function between renders, mostly so that a memoized child gets the same props. Don't add them everywhere: they cost memory and comparisons, they do nothing when props change anyway (for example a new object literal each render), and React Compiler can add this memoization automatically. Measure first.

```tsx
import { memo, useCallback, useMemo, useState } from 'react';

const ProductList = memo(function ProductList({ items, onSelect }: {
  items: Product[];
  onSelect: (id: number) => void;
}) {
  return <ul>{items.map((p) => <li key={p.id} onClick={() => onSelect(p.id)}>{p.name}</li>)}</ul>;
});

export function Shop({ products }: { products: Product[] }) {
  const [query, setQuery] = useState('');
  const [selected, setSelected] = useState<number | null>(null);

  const filtered = useMemo(
    () => products.filter((p) => p.name.toLowerCase().includes(query.toLowerCase())),
    [products, query],
  );
  const handleSelect = useCallback((id: number) => setSelected(id), []);

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <ProductList items={filtered} onSelect={handleSelect} />
      {selected !== null && <p>Selected #{selected}</p>}
    </>
  );
}
```

> **Angular equivalent:** `computed()` caches derived values, and OnPush/signals skip checking components whose inputs didn't change.

### 4. When do you choose `useReducer` over `useState`?

Use `useReducer` when several pieces of state change together or the next state depends on the action type, like a cart or a multi-step form. All the update logic sits in one pure function, which is easy to unit-test without rendering anything. Components just `dispatch` actions that describe what happened.

```tsx
import { useReducer } from 'react';

type Item = { id: number; name: string; qty: number };
type Action =
  | { type: 'add'; item: Omit<Item, 'qty'> }
  | { type: 'remove'; id: number }
  | { type: 'clear' };

export function cartReducer(state: Item[], action: Action): Item[] {
  switch (action.type) {
    case 'add': {
      const found = state.find((i) => i.id === action.item.id);
      return found
        ? state.map((i) => (i.id === action.item.id ? { ...i, qty: i.qty + 1 } : i))
        : [...state, { ...action.item, qty: 1 }];
    }
    case 'remove':
      return state.filter((i) => i.id !== action.id);
    case 'clear':
      return [];
  }
}

export function Cart() {
  const [items, dispatch] = useReducer(cartReducer, []);
  return <button onClick={() => dispatch({ type: 'add', item: { id: 1, name: 'Pen' } })}>Add pen ({items.length})</button>;
}
```

> **Angular equivalent:** an NgRx reducer, or a service with a signal updated through methods.

### 5. What is a custom hook, and what makes a good one?

A custom hook is a function whose name starts with `use` and that calls other hooks, so you can reuse stateful logic (not UI) across components. Each component that calls it gets its own independent state. A good hook has a small, clear API, cleans up after itself, and hides details like timers or subscriptions.

```tsx
import { useEffect, useState } from 'react';

export function useDebounce<T>(value: T, delay = 300): T {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);

  return debounced;
}

// const debouncedQuery = useDebounce(query, 400);
```

> **Angular equivalent:** an injectable service or a reusable function that uses `inject()` and signals in an injection context.

### 6. How do `Suspense` and `lazy` work?

`lazy` loads a component's code only when it is first rendered, which splits it into its own bundle chunk. While the code (or data from a Suspense-enabled source) is loading, the nearest `<Suspense>` boundary shows its `fallback`. You choose where boundaries go to control which parts of the page wait together.

```tsx
import { lazy, Suspense } from 'react';

const Reports = lazy(() => import('./Reports')); // Reports.tsx must have a default export

export function Dashboard() {
  return (
    <Suspense fallback={<p>Loading reports…</p>}>
      <Reports />
    </Suspense>
  );
}
```

> **Angular equivalent:** `loadComponent` in routes, or a `@defer` block with `@placeholder` / `@loading`.

### 7. What is an error boundary, and what does it not catch?

An error boundary is a class component that catches errors thrown while rendering its children and shows a fallback instead of unmounting the whole app. It does not catch errors in event handlers, in async code like `setTimeout` or `fetch` callbacks, or in itself; handle those with `try/catch` or state. There is no hook version, so teams often use the `react-error-boundary` package.

```tsx
import { Component, type ErrorInfo, type ReactNode } from 'react';

type Props = { fallback: ReactNode; children: ReactNode };

export class ErrorBoundary extends Component<Props, { hasError: boolean }> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    console.error(error, info.componentStack); // send to your logging service
  }

  render() {
    return this.state.hasError ? this.props.fallback : this.props.children;
  }
}

// <ErrorBoundary fallback={<p>Something went wrong.</p>}><Widget /></ErrorBoundary>
```

> **Angular equivalent:** a global `ErrorHandler`; a `@defer` block's `@error` covers loading failures only.

### 8. What are concurrent features like `useTransition` and `useDeferredValue`?

React can now pause a slow render and handle urgent updates (like typing) first. `useTransition` marks a state update as non-urgent and gives you `isPending`; in React 19 the function you pass can also be async. `useDeferredValue` gives you a copy of a value that "lags behind" during heavy renders, so the input stays responsive while the expensive list catches up.

```tsx
import { useDeferredValue, useState, useTransition } from 'react';

export function SearchPage() {
  const [query, setQuery] = useState('');
  const deferredQuery = useDeferredValue(query);   // list renders with the lagging value
  const [tab, setTab] = useState('all');
  const [isPending, startTransition] = useTransition();

  return (
    <>
      <input value={query} onChange={(e) => setQuery(e.target.value)} />
      <button onClick={() => startTransition(() => setTab('archived'))}>
        Archived {isPending && '…'}
      </button>
      <HeavyResults query={deferredQuery} tab={tab} />
    </>
  );
}
```

> **Angular equivalent:** none built in; you would debounce with RxJS (`debounceTime`) or move work into `@defer`.

### 9. What are Actions and `useActionState` in React 19?

An Action is an (often async) function that you run inside a transition, for example by passing it to `<form action={...}>`. `useActionState(fn, initialState)` returns the latest result, a wrapped action to give the form, and an `isPending` flag; your function receives the previous state and the `FormData`. `useFormStatus` from `react-dom` lets a child (like a submit button) read the pending state of its parent form.

```tsx
import { useActionState } from 'react';
import { useFormStatus } from 'react-dom';

type State = { error: string | null; ok: boolean };

async function saveName(_prev: State, formData: FormData): Promise<State> {
  const name = String(formData.get('name') ?? '');
  if (name.length < 2) return { error: 'Name is too short', ok: false };
  await fetch('/api/profile', { method: 'POST', body: formData });
  return { error: null, ok: true };
}

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? 'Saving…' : 'Save'}</button>;
}

export function ProfileForm() {
  const [state, formAction] = useActionState(saveName, { error: null, ok: false });
  return (
    <form action={formAction}>
      <input name="name" />
      <SubmitButton />
      {state.error && <p className="text-red-600">{state.error}</p>}
      {state.ok && <p>Saved!</p>}
    </form>
  );
}
```

### 10. What does `useOptimistic` do?

`useOptimistic` shows a temporary, hopeful version of state while an async Action is running, for example adding a message to the list before the server confirms it. When the Action finishes, React drops the optimistic value and shows the real state again, so if the request failed the item simply disappears (you should also show an error). The optimistic update must happen inside an Action or transition.

```tsx
import { useOptimistic } from 'react';

type Message = { text: string; sending?: boolean };

export function Chat({ messages, send }: { messages: Message[]; send: (text: string) => Promise<void> }) {
  const [optimistic, addOptimistic] = useOptimistic(
    messages,
    (state, text: string) => [...state, { text, sending: true }],
  );

  async function formAction(formData: FormData) {
    const text = String(formData.get('text'));
    addOptimistic(text);
    await send(text); // parent updates `messages` when the server confirms
  }

  return (
    <>
      <ul>{optimistic.map((m, i) => <li key={i}>{m.text}{m.sending && ' (sending…)'}</li>)}</ul>
      <form action={formAction}><input name="text" /><button>Send</button></form>
    </>
  );
}
```

### 11. What is the `use` API?

`use` reads the value of a promise or a context during render. With a promise, the component suspends until it resolves, so it needs a `<Suspense>` boundary above it (and an error boundary for rejections). Unlike hooks, `use` can be called inside conditions and loops. Don't create the promise inside the same component render; pass in a promise created outside (for example by a server component, router loader or cache).

```tsx
import { Suspense, use } from 'react';

type User = { name: string };

function UserName({ userPromise }: { userPromise: Promise<User> }) {
  const user = use(userPromise); // suspends until resolved
  return <h2>{user.name}</h2>;
}

export function Page({ userPromise }: { userPromise: Promise<User> }) {
  return (
    <Suspense fallback={<p>Loading…</p>}>
      <UserName userPromise={userPromise} />
    </Suspense>
  );
}

// Context can be read conditionally:
// if (showTheme) { const theme = use(ThemeContext); }
```

### 12. What are Server Components vs Client Components?

Server Components run only on the server (at build time or per request), can be `async`, read data directly, and send no JavaScript to the browser for themselves. Client Components are marked with `'use client'` at the top of the file and are needed for state, effects, event handlers and browser APIs. They need a framework that supports them, such as Next.js App Router; a plain Vite SPA uses only client components. Server Functions marked `'use server'` let client code call server code, for example as a form action.

```tsx
// app/users/page.tsx — Server Component (no directive)
import { LikeButton } from './LikeButton';

export default async function UsersPage() {
  const users: { id: number; name: string }[] = await fetch('https://jsonplaceholder.typicode.com/users').then((r) => r.json());
  return <ul>{users.map((u) => <li key={u.id}>{u.name} <LikeButton /></li>)}</ul>;
}

// app/users/LikeButton.tsx — Client Component
'use client';
import { useState } from 'react';

export function LikeButton() {
  const [liked, setLiked] = useState(false);
  return <button onClick={() => setLiked(!liked)}>{liked ? '♥' : '♡'}</button>;
}
```

> **Angular equivalent:** none directly; Angular SSR renders the full app on the server, then hydrates it in the browser.

### 13. How do you find and fix a performance problem?

Measure before optimizing. Record an interaction with the React DevTools Profiler to see which components rendered, why, and how long they took; use the browser Performance panel and Core Web Vitals (LCP, INP, CLS) for the full picture. Typical fixes: move state down closer to where it's used, split large contexts, memoize expensive children, virtualize long lists, and lazy-load heavy routes.

```tsx
import { Profiler, type ProfilerOnRenderCallback } from 'react';

const onRender: ProfilerOnRenderCallback = (id, phase, actualDuration) => {
  if (actualDuration > 16) console.warn(`${id} ${phase} took ${actualDuration.toFixed(1)}ms`);
};

export function App() {
  return (
    <Profiler id="ProductGrid" onRender={onRender}>
      <ProductGrid />
    </Profiler>
  );
}
```

### 14. How do you choose a state management approach?

Split state by kind. Server data (cached API responses) belongs in a data library like TanStack Query or RTK Query, or in framework loaders. URL state (filters, page) belongs in the URL. Local UI state stays in `useState`/`useReducer`. Only truly global client state (auth user, theme, a complex cart) needs context or a store like Zustand or Redux Toolkit; choose Redux Toolkit when you want strict patterns and devtools across a large team.

```tsx
import { create } from 'zustand';

type CartStore = {
  items: string[];
  add: (item: string) => void;
};

export const useCart = create<CartStore>((set) => ({
  items: [],
  add: (item) => set((s) => ({ items: [...s.items, item] })),
}));

// In a component: select only what you need, so it re-renders less
// const count = useCart((s) => s.items.length);
```

> **Angular equivalent:** services with signals for simple cases, NgRx Signal Store or NgRx Store for larger apps.

### 15. How do you test components with React Testing Library?

React Testing Library tests components the way a user uses them: find elements by role, label or text, interact with `userEvent`, and assert on what appears on screen, not on internal state. Prefer `getByRole` for accessibility, `findBy*` for things that appear after async work, and mock the network at the boundary (mocked `fetch` or MSW).

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { expect, test } from 'vitest';
import { Counter } from './Counter';

test('increments the counter', async () => {
  const user = userEvent.setup();
  render(<Counter />);

  await user.click(screen.getByRole('button', { name: /count/i }));

  expect(screen.getByRole('button')).toHaveTextContent('Count: 3');
});
```

> **Angular equivalent:** `TestBed` with `ComponentFixture`, or Angular Testing Library which has the same API style.

### 16. How do micro-frontends with Module Federation work in React?

Module Federation lets separately built and deployed apps share code at runtime: a remote "exposes" modules, and a host loads them from the remote's `remoteEntry.js`. Shared libraries like `react` and `react-dom` must be marked `singleton`, otherwise two copies of React break hooks. In the host, load the remote with `lazy` inside `Suspense` and an error boundary, because the remote may be down. Webpack 5 and Rspack support it, and the `@module-federation/enhanced` packages add runtime APIs and type hints.

```ts
// remote (cart) webpack/rspack config
new ModuleFederationPlugin({
  name: 'cart',
  filename: 'remoteEntry.js',
  exposes: { './CartWidget': './src/CartWidget' },
  shared: { react: { singleton: true }, 'react-dom': { singleton: true } },
});

// host config
new ModuleFederationPlugin({
  name: 'shell',
  remotes: { cart: 'cart@https://cart.example.com/remoteEntry.js' },
  shared: { react: { singleton: true }, 'react-dom': { singleton: true } },
});
```

```tsx
// host component
const CartWidget = lazy(() => import('cart/CartWidget'));

<ErrorBoundary fallback={<p>Cart is unavailable</p>}>
  <Suspense fallback={<p>Loading cart…</p>}>
    <CartWidget />
  </Suspense>
</ErrorBoundary>
```

> **Angular equivalent:** `@angular-architects/module-federation` (webpack) or Native Federation, with `loadRemoteModule()` in a lazy route.

### 17. How do you make a React app accessible?

Start with semantic HTML: real `<button>`, `<a>`, `<label>`, headings in order, and lists, which give keyboard support and screen reader roles for free. Every input needs a label, images need `alt`, focus must be visible and managed (for example moved into a dialog and back), and dynamic updates can be announced with `aria-live`. Test with the keyboard, a screen reader and tools like axe; `getByRole` in tests also checks this.

```tsx
import { useId } from 'react';

export function EmailInput({ error }: { error?: string }) {
  const id = useId();
  return (
    <div>
      <label htmlFor={id}>Email</label>
      <input
        id={id}
        type="email"
        aria-invalid={!!error}
        aria-describedby={error ? `${id}-error` : undefined}
      />
      {error && <p id={`${id}-error`} role="alert" className="text-red-600">{error}</p>}
    </div>
  );
}
```

> **Angular equivalent:** the same HTML rules, plus the Angular CDK `a11y` package (`FocusTrap`, `LiveAnnouncer`).

### 18. What problems do stale closures cause, and how do you fix them?

Every render creates new functions that "capture" the props and state of that render. If an effect, timer or callback keeps an old function, it keeps reading old values. Fix it by listing the value in the dependency array, using the updater form of `setState`, or keeping the latest value in a ref; React 19.2 also adds `useEffectEvent` for event-like logic inside effects.

```tsx
import { useEffect, useState } from 'react';

export function Ticker() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      // ❌ setCount(count + 1) would always read count = 0 (stale closure)
      setCount((c) => c + 1); // ✅ always uses the latest value
    }, 1000);
    return () => clearInterval(id);
  }, []);

  return <p>{count}</p>;
}
```

> **Angular equivalent:** less common, because signals are read when needed (`count()`), not captured per render.

---

← Back to the [React practice index](https://github.com/Kamleshwarmaurya/react-practice-index)
