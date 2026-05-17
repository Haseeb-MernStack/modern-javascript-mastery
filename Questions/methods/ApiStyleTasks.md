# New Practice Set — REAL **API Style** Data

These tasks are very close to:

- backend responses
- React state data
- MongoDB documents
- dashboard logic

---

## Task 1 — Get Available Products

```js
const products = [
  { name: "Phone", available: true },
  { name: "Laptop", available: false },
  { name: "Mouse", available: true },
];
```

Expected:

```js
[
  { name: "Phone", available: true },
  { name: "Mouse", available: true },
];
```

Use:

```js
filter();
```

## Task 2 — Get Only User Emails

```js
const users = [
  { name: "Ali", email: "ali@gmail.com" },
  { name: "Haseeb", email: "haseeb@gmail.com" },
];
```

Expected:

```js
["ali@gmail.com", "haseeb@gmail.com"];
```

Use:

```js
map();
```

## Task 3 — Find Expensive Product

Find first product whose price is greater than 1000.

```js
const products = [
  { name: "Phone", price: 500 },
  { name: "Laptop", price: 2000 },
  { name: "PC", price: 3000 },
];
```

Use:

```js
find();
```

Expected:

```js
{ name: "Laptop", price: 2000 }
```

## Task 4 — Total Marks

```js
const marks = [80, 90, 70, 60];
```

Expected:

```js
300;
```

Use:

```js
reduce();
```

## Task 5 — Chaining Practice 🔥

Get names of in-stock products only.

```js
const products = [
  { name: "Phone", inStock: true },
  { name: "Laptop", inStock: false },
  { name: "Mouse", inStock: true },
];
```

Expected:

```js
["Phone", "Mouse"];
```

Use:

```js
filter();
map();
```

---

## Task 6 — Average Marks

```js
const students = [
  { name: "Ali", marks: 80 },
  { name: "Haseeb", marks: 90 },
  { name: "Malik", marks: 70 },
];
```

Expected:

```js
80;
```

Use:

```js
reduce();
```
