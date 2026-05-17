# NEXT LEVEL — REAL **REACT LOGIC** 🔥

---

Now let’s move into:

- updating objects
- updating arrays
- deleting items
- toggling values

These are SUPER important for React state management.

---

## Task 1 — Update User Age

```js
const user = {
  name: "Ali",
  age: 20,
};
```

Update age to:

```js
25;
```

**WITHOUT** mutating original object.

Use:

```js
spread operator
```

## Task 2 — Remove Product

```js
const products = [
  { id: 1, name: "Phone" },
  { id: 2, name: "Laptop" },
  { id: 3, name: "Mouse" },
];
```

Remove product with:

```js
id: 2;
```

Use:

```js
filter();
```

## Task 3 — Toggle Boolean (VERY IMPORTANT)

```js
const todo = {
  title: "Code",
  completed: false,
};
```

Toggle completed to:

```js
true;
```

**WITHOUT** mutating original object.

## Task 4 — Update User in Array (REAL REACT)

```js
const users = [
  { id: 1, name: "Ali" },
  { id: 2, name: "Haseeb" },
];
```

Update user with id 2 to:

```js
{
  name: "Malik";
}
```

Expected:

```js
[
  { id: 1, name: "Ali" },
  { id: 2, name: "Malik" },
];
```

Use:

```js
map()
spread operator
```

## Task 5 — Real Dashboard Logic

Get total price of only in-stock products.

```js
const products = [
  { name: "Phone", price: 500, inStock: true },
  { name: "Laptop", price: 2000, inStock: false },
  { name: "Mouse", price: 100, inStock: true },
];
```

Expected:

```js
600;
```

Use:

```js
filter();
reduce();
```

These are real frontend interview patterns now.
