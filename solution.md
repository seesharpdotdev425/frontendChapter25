# Junior vs Senior Code — 5 Key Patterns

> Short, sharp comparisons that demonstrate senior-level thinking in interviews.

---

## 1. Conditional Logic — Lookup Maps vs If/Else

**Junior:**
```javascript
function getDiscount(user) {
  if (user.role === 'admin') return 30;
  else if (user.role === 'member') return 20;
  else if (user.role === 'guest') return 5;
  else return 0;
}
```

**Senior:**
```javascript
const DISCOUNTS = { admin: 30, member: 20, guest: 5 };
const getDiscount = (user) => DISCOUNTS[user.role] ?? 0;
```

### Why the senior version is better

- **Time complexity:** The junior version runs through conditions sequentially — worst case checks all 4 branches (O(n)). The senior version does a direct hash map lookup (O(1)), regardless of how many roles exist.
- **Open/Closed Principle:** Adding a new role in the junior version means touching the function logic, adding another `else if`, and risking a bug. In the senior version, you just add a key to the `DISCOUNTS` object — the function never changes.
- **Testability:** The map can be imported, validated, or generated from a backend config. The `if/else` chain is hardcoded logic that can only be tested by calling the function repeatedly.
- **Scalability:** Imagine 20 roles. The junior version becomes 20 `else if` blocks — unreadable. The senior version stays a clean object, potentially loaded from an API or config file.
- **`??` vs `||`:** The nullish coalescing operator (`??`) only falls back to `0` when the lookup returns `null` or `undefined`. If we used `||`, a discount of `0` (a valid value) would incorrectly trigger the fallback. This is a subtle but critical distinction seniors understand.

---

## 2. Null Checks — Optional Chaining

**Junior:**
```javascript
let city = 'Unknown';
if (user && user.address && user.address.city) {
  city = user.address.city;
}
```

**Senior:**
```javascript
const city = user?.address?.city ?? 'Unknown';
```

### Why the senior version is better

- **Falsy value bug:** The junior version uses `&&` which is truthy/falsy based. If `user.address.city` is `""` (empty string) — a valid city value in some systems — the junior code incorrectly falls back to `'Unknown'`. The senior version with `??` only falls back on `null`/`undefined`, preserving `""`, `0`, and `false` as valid values.
- **Immutability:** The junior code uses `let` and reassigns. The senior code uses `const` — the value is set once, can't be accidentally mutated later in the function.
- **Readability at scale:** When you have deeply nested objects (common with API responses), the junior pattern explodes:
  ```javascript
  // Junior — checking 5 levels deep
  if (res && res.data && res.data.user && res.data.user.profile && res.data.user.profile.avatar) { ... }

  // Senior
  const avatar = res?.data?.user?.profile?.avatar;
  ```
- **Maintenance safety:** If the data shape changes (e.g., `address` is renamed to `location`), the junior version requires fixing 2 places in the same line (`user.address && user.address.city`). The senior version has a single chain to update.
- **TypeScript synergy:** Optional chaining integrates directly with TypeScript's type narrowing. The compiler understands that after `user?.address?.city`, the type is `string | undefined` — enabling better static analysis than manual `&&` guards.

---

## 3. Async Error Handling — Tuple Pattern

**Junior:**
```javascript
fetch('/api/data')
  .then(res => res.json())
  .then(data => console.log(data))
  .catch(err => console.log(err));
```

**Senior:**
```javascript
const [err, data] = await fetchData('/api/data');
if (err) return handleError(err);
render(data);

async function fetchData(url) {
  try {
    const res = await fetch(url);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return [null, await res.json()];
  } catch (e) {
    return [e, null];
  }
}
```

### Why the senior version is better

- **Silent failure prevention:** The junior code does `.catch(err => console.log(err))` — it logs and continues. The caller has no idea something failed. The UI might show stale data, empty state, or crash later. The tuple pattern forces the caller to check `err` explicitly before using `data`.
- **HTTP status awareness:** `fetch` does NOT reject on 404 or 500 — it only rejects on network failure. The junior code happily calls `.json()` on a 500 response and might parse an error HTML page as JSON, causing a cryptic runtime error. The senior version checks `res.ok` and throws with the actual status code.
- **Flat control flow:** The junior `.then().then().catch()` creates a chain where it's unclear which step failed. If `.json()` fails, was it a network error or a malformed response? The senior version has a flat `if (err)` check — easy to add logging, retry logic, or user-facing error messages at the call site.
- **Composability:** The tuple pattern works identically for any async operation:
  ```javascript
  const [err1, user] = await fetchData('/api/user');
  const [err2, orders] = await fetchData(`/api/orders/${user.id}`);
  ```
  Each step can be handled independently. With `.then()` chains, error handling collapses into a single `.catch()` with no context about which step failed.
- **This is a real pattern:** Go, Rust, and Elixir all use this approach. Interviewers recognize it as a sign of cross-language architectural thinking, not just "JavaScript developer."

---

## 4. React Props — Destructure + Rest Spread

**Junior:**
```jsx
function Button(props) {
  return (
    <button className={props.primary ? 'btn-primary' : 'btn-default'}
            onClick={props.onClick}>
      {props.label}
    </button>
  );
}
```

**Senior:**
```jsx
function Button({ label, onClick, variant = 'default', ...rest }) {
  return (
    <button className={`btn-${variant}`} onClick={onClick} {...rest}>
      {label}
    </button>
  );
}
```

### Why the senior version is better

- **Accessibility for free:** The junior component only accepts `primary`, `onClick`, and `label`. If you need `disabled`, `aria-label`, `data-testid`, or `type="submit"`, you must add each one manually as a new prop. The senior version's `...rest` forwards ALL native HTML attributes automatically — accessibility and testing support without changing the component.
- **Boolean prop trap:** `props.primary ? 'btn-primary' : 'btn-default'` only supports two variants. What happens when design adds `'danger'`, `'ghost'`, `'outline'`? You'd need `props.primary`, `props.danger`, `props.ghost` — multiple booleans that can conflict. The senior version uses a single `variant` string prop that maps cleanly: `variant="danger"`.
- **Default values are explicit:** `variant = 'default'` in the function signature is self-documenting. Anyone reading the code immediately knows the default. In the junior version, the default (`'btn-default'`) is buried inside the ternary logic.
- **Prop drilling visibility:** When you destructure, you can see at a glance exactly which props the component consumes vs. passes through. With `props.x` scattered through JSX, you have to read the entire render function to understand the component's API.
- **Performance (minor but real):** Destructuring at the parameter level means React's dev tools and memoization (`React.memo`) can work more predictably. When using `props.x` everywhere, it's harder to determine which prop changes should trigger re-renders.

---

## 5. Event Cleanup — Memory Leak Prevention

**Junior:**
```jsx
useEffect(() => {
  window.addEventListener('resize', handleResize);
}, []);
// ⚠️ Never removed — memory leak
```

**Senior:**
```jsx
useEffect(() => {
  window.addEventListener('resize', handleResize);
  return () => window.removeEventListener('resize', handleResize);
}, []);
```

### Why the senior version is better

- **Memory leak:** When the component unmounts (user navigates away, conditional render removes it), the junior version leaves the event listener attached to `window`. Every time the component re-mounts, it adds ANOTHER listener. After 10 mount/unmount cycles, `handleResize` fires 10 times per resize event — degrading performance and potentially causing bugs (stale closures updating unmounted component state).
- **React StrictMode double-mount:** In development, React 18+ mounts every component twice to surface exactly this kind of bug. Without cleanup, you'd see double event firing immediately, but many developers dismiss it as "a StrictMode thing" and ship the bug to production.
- **Stale closure crashes:** If `handleResize` references component state or calls `setState`, the orphaned listener will try to update state on an unmounted component. In React 17 this caused the console warning: *"Can't perform a React state update on an unmounted component."* In React 18+ it can cause silent data corruption.
- **This pattern applies everywhere:** The cleanup function isn't just for event listeners. It's the same pattern for:
  ```javascript
  // Timers
  useEffect(() => {
    const id = setInterval(poll, 5000);
    return () => clearInterval(id);
  }, []);

  // WebSocket
  useEffect(() => {
    const ws = new WebSocket(url);
    return () => ws.close();
  }, [url]);

  // AbortController
  useEffect(() => {
    const ctrl = new AbortController();
    fetch(url, { signal: ctrl.signal });
    return () => ctrl.abort();
  }, [url]);
  ```
- **Interview signal:** Missing cleanup is one of the top 3 things interviewers look for in React coding rounds. It instantly separates someone who's built production SPAs from someone who's only built tutorial apps. A senior will write the cleanup line reflexively — it's muscle memory.

---

## Quick Reference

| # | Area | Junior | Senior | Key Takeaway |
|---|------|--------|--------|--------------|
| 1 | Branching | `if/else` chains | Lookup map + `??` | Data-driven, O(1), extensible |
| 2 | Null checks | `&&` chains + `let` | `?.` + `??` + `const` | Handles falsy values correctly |
| 3 | Async errors | `.catch(console.log)` | Tuple `[err, data]` | Forces explicit error handling |
| 4 | React props | `props.x` + boolean flags | Destructure + `...rest` | Forwards native attrs for free |
| 5 | Event cleanup | Add listener only | Add + return cleanup | Prevents memory leaks on unmount |
