# **NULLISH COALESCING** MASTER TASK 🔥

You’ll practice:

- fallback values
- API safety
- React-style defaults
- backend responses
- combining with optional chaining

---

## Task 1 — Basic Nullish Coalescing

```js
const username = null;
```

Use:

```js
??
```

Print:

```js
Guest
```

## Task 2 — Undefined Value

```js
const email = undefined;
```

Print:

```js
"No Email"
```

## Task 3 — Empty String Difference 🔥

Create:

```js
const name = "";
```

Compare:

```js
||
??
```

See difference.

## Task 4 — Zero Difference 🔥

Create:

```js
const price = 0;
```

Compare:

```js
price || 100
price ?? 100
```

**VERY** important backend/frontend concept.

## Task 5 — Optional Chaining + ?? 🔥

```js
const user = {};
```

Safely print:

```js
user?.profile?.email ?? "No Email"
```

## Task 6 — React Props Style 🔥

Create:

```js
function Card(props)
```

Print:

```js
props?.title ?? "No Title"
```

## Task 7 — Backend API Response 🔥

```js
const response = {
data:null
};
```

Print:

```js
response.data ?? "No Data Found"
```

## Task 8 — Real MERN Dashboard 🔥

```js
const dashboard = {
revenue:0
};
```

Print:

```js
revenue using ||
revenue using ??
```

Observe difference carefully.

## Task 9 — Function Defaults Alternative 🔥

Create:

```js
function greet(name)
```

Use:

```js
name ?? "Guest"
```

inside function.

## Task 10 — Real Backend Controller 🔥🔥

```js
function login(email)
```

Print:

```js
email
OR 
"Email Required"
```