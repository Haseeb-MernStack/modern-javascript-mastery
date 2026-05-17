# NEXT LEVEL TASKS (REAL **FRONTEND** STYLE)

---

## Task 1 — Destructuring

```js
const user = {
  name: "Malik",
  age: 22,
  city: "Islamabad",
};
```

Extract:

```js
name;
city;
```

using destructuring.

## Task 2 — Spread Operator

Merge arrays:

```js
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
```

Expected:

```js
[1, 2, 3, 4, 5, 6];
```

Use:

```js
...
```

## Task 3 — Object Update

Add new property:

```js
const user = {
  name: "Ali",
  age: 20,
};
```

Add:

```js
isAdmin: true;
```

using spread operator.

## Task 4 — Real React Style

Update state-like array:

```js
const users = [
  { id: 1, name: "Ali" },
  { id: 2, name: "Haseeb" },
];
```

Add new user **WITHOUT** mutating original array.

Expected:

```js
[
  { id: 1, name: "Ali" },
  { id: 2, name: "Haseeb" },
  { id: 3, name: "Malik" },
];
```

Use:

```js
spread operator
```

## Task 5 — Object map()

Get all usernames.

```js
const users = [
  { username: "ali123" },
  { username: "haseeb99" },
  { username: "malik_dev" },
];
```

Expected:

```js
["ali123", "haseeb99", "malik_dev"];
```

These are now close to real React state-management patterns.
