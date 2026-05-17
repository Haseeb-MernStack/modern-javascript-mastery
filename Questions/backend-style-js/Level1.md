# BACKEND STYLE TASK SET — **LEVEL 1** 🔥

---

These simulate:

- MongoDB data
- Express routes
- API responses

---

## Task 1 — Find User By Email

```js
const users = [
  { id: 1, email: "ali@gmail.com" },
  { id: 2, email: "malik@gmail.com" },
];
```

Find:

```js
"malik@gmail.com";
```

Use:

```js
find();
```

Expected:

```js
{ id:2, email:"malik@gmail.com" }
```

## Task 2 — Check Login

```js
const users = [
  {
    email: "admin@gmail.com",
    password: "12345",
  },
];
```

Check if:

```js
email === "admin@gmail.com";
password === "12345";
```

Expected:

```js
"Login Success";
```

Else:

```js
"Invalid Credentials";
```

Use:

```js
find();
```

## Task 3 — Get Total Cart Price

```js
const cart = [
  { name: "Phone", price: 500, qty: 2 },
  { name: "Mouse", price: 100, qty: 3 },
];
```

Expected:

```js
1300;
```

Because:

```js
500 _ 2 = 1000
100 _ 3 = 300
```

Use:

```js
reduce();
```

## Task 4 — Remove User By ID

```js
const users = [
  { id: 1, name: "Ali" },
  { id: 2, name: "Malik" },
  { id: 3, name: "Haseeb" },
];
```

Remove:

```js
id: 2;
```

Use:

```js
filter();
```

## Task 5 — Add New Product

```js
const products = [{ id: 1, name: "Phone" }];
```

Add:

```js
{id:2, name:"Laptop"}
```

**WITHOUT** mutating original array.

Use:

```js
spread operator
```

## Task 6 — Update Product Price

```js
const products = [
  { id: 1, name: "Phone", price: 500 },
  { id: 2, name: "Laptop", price: 1000 },
];
```

Update laptop price to:

```js
1500;
```

Use:

```js
map()
spread operator
```

## Task 7 — Get Active Users

```js
const users = [
  { name: "Ali", active: true },
  { name: "Malik", active: false },
  { name: "Haseeb", active: true },
];
```

Expected:

```js
[
  { name: "Ali", active: true },
  { name: "Haseeb", active: true },
];
```

Use:

```js
filter();
```

## Task 8 — Simulate Database Search 🔥

```js
const posts = [
  { id: 1, title: "JavaScript" },
  { id: 2, title: "React" },
  { id: 3, title: "Node" },
];
```

Find post with:

```js
id: 3;
```

If found:

```js
"Post Found";
```

Else:

```js
"Post Not Found";
```

This simulates backend route logic.

## Task 9 — Calculate Order Total

```js
const orders = [
  { product: "Phone", total: 500 },
  { product: "Laptop", total: 2000 },
  { product: "Mouse", total: 100 },
];
```

Expected:

```js
2600;
```

Use:

```js
reduce();
```

## Task 10 — Get Usernames Only

```js
const users = [
  { username: "ali_dev" },
  { username: "malik_js" },
  { username: "haseeb_node" },
];
```

Expected:

```js
["ali_dev", "malik_js", "haseeb_node"];
```

Use:

```js
map();
```

These are now very close to actual Express + MongoDB controller logic.
