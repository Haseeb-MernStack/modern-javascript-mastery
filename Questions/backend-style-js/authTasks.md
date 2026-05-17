# NEXT **BACKEND-STYLE** LEVEL 🔥

---

Now you should practice:

- validation
- duplicate checking
- signup logic
- role checking
- token-like logic
- async simulation

These are VERY important for Node.js + Express + MongoDB.

---

## TASK SET — AUTH STYLE 🔥

## Task 1 — Check Duplicate Email

```js
const users = [
  {
    email: "ali@gmail.com",
  },
  {
    email: "malik@gmail.com",
  },
];
```

Check if:

```js
"ali@gmail.com";
```

- already exists.

Expected:

```js
"Email Already Exists";
```

Else:

```js
"Email Available";
```

Use:

- find();

## Task 2 — Add User If Not Exists

If email does NOT exist:

```js
{
  email: "new@gmail.com";
}
```

- then add user.

Use:

- find()
- spread operator

## Task 3 — Admin Check

```js
const users = [
  { name: "Ali", role: "user" },
  { name: "Malik", role: "admin" },
];
```

- Find all admins.

Use:

- filter();

## Task 4 — Total Revenue

```js
const payments = [
  {
    amount: 500,
  },
  {
    amount: 1000,
  },
  {
    amount: 200,
  },
];
```

Expected:

```js
1700;
```

Use:

- reduce();

## Task 5 — Simulate API Response

```js
const products = [
  { id: 1, name: "Phone" },
  { id: 2, name: "Laptop" },
];
```

- Find product id 2.

If found:

```js
{
success:true,
data: product
}
```

Else:

```js
{
success:false,
message:"Product Not Found"
}
```

This is **VERY** real backend controller thinking.
