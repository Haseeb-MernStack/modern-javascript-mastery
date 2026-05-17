# BACKEND **CONTROLLER** TASKS 🔥

---

These simulate:

- Express controllers
- MongoDB operations
- API endpoints

---

## Task 1 — Register User

Create function:

```js
registerUser(name, email, password);
```

Rules:

- if email already exists:

```js
reject("Email Already Exists");
```

otherwise:

```js
resolve("User Registered");
```

Use:

- Promise
- find()
- async/await

Example Data

```js
const users = [
  {
    email: "admin@gmail.com",
  },
];
```

## Task 2 — Login Controller

Create:

```js
loginUser(email, password);
```

If correct:

```js
{
success:true,
token:"abc123"
}
```

Else:

```js
{
success:false,
message:"Invalid Credentials"
}
```

Use:

- Promise
- async/await

## Task 3 — Fetch All Products

Create fake database fetch:

```js
getProducts();
```

Return products after:

```js
2 seconds
```

Use:

- Promise;
- setTimeout;

## Task 4 — Delete Product

Create:

```js
deleteProduct(id);
```

- Remove product from array.

If deleted:

```js
"Product Deleted";
```

Else:

```js
"Product Not Found";
```

Use:

- find()
- filter()

## Task 5 — Update Product Price

Create:

```js
updatePrice(id, newPrice);
```

Update product price using:

```js
map()
spread operator
```

Return updated array.

## Task 6 — Protected Route Simulation 🔥

Create:

```js
getProfile(token);
```

If token exists:

```js
resolve({
  name: "Malik",
  email: "malik@gmail.com",
});
```

Else:

```js
reject("Unauthorized");
```

This simulates **JWT** protected routes.

## Task 7 — Order Controller

```js
createOrder(cart);
```

Calculate:

```js
total items
total price
```

Return:

```js
{
totalItems: ?,
totalPrice: ?
}
```

Example:

```js
const cart = [
  { name: "Phone", price: 500, qty: 2 },
  { name: "Mouse", price: 100, qty: 1 },
];
```

Expected:

```js
{
totalItems:3,
totalPrice:1100
}
```

## Task 8 — Dashboard Stats 🔥

Given:

```js
const users = [
  {
    active: true,
  },
  {
    active: false,
  },
  {
    active: true,
  },
];
```

Return:

```js
{
totalUsers:3,
activeUsers:2,
inactiveUsers:1
}
```

Use:

- filter().length;

---

## WHY THESE TASKS **MATTER** 🔥

These **simulate** REAL:

- Express routes
- MongoDB queries
- dashboard APIs
- admin panels
- ecommerce logic
- JWT auth flow

You are now **VERY** close to real backend **MERN** patterns.
