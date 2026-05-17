# DEFAULT PARAMETERS MASTER TASK 🔥

You’ll practice:

- basic defaults
- multiple defaults
- objects + defaults
- backend validation style
- React-style patterns

---

## Task 1 — Basic Default Parameter

Create function:

```js
greet(name = "Guest")
```

Print:

```js
Hello Guest
```

if no argument passed.

## Task 2 — Multiple Default Parameters

Create:

```js
function add(a = 0, b = 0)
```

Return:

```js
sum
```

## Task 3 — Default Boolean

Create:

```js
function login(isLoggedIn = false)
```

Print:

```js
"Logged In"
"Please Login"
```

## Task 4 — Backend Validation Style 🔥

Create:

```js
function register(name = "", email = "")
```

If missing:

```js
All fields required
```

Else:

```js
Registration Success
```

## Task 5 — Object Parameter with Default 🔥

Create:

```js
function createUser(user = {})
```

Print:

```js
user.name
```

**WITHOUT** crashing.

## Task 6 — Array Default

Create:

```js
function printItems(items = [])
```

Loop through items and print them.

## Task 7 — Real MERN Cart Style 🔥

Create:

```js
function calculateTotal(price = 0, qty = 1)
```

Return:

```js
price * qty
```

## Task 8 — React Props Style 🔥

Create:

```js
function Card(title = "No Title")
```

Print title.

## Task 9 — Destructuring + Defaults 🔥

Create:

```js
function dashboard({
    users = 0,
    revenue = 0
} = {});
```

Print both values.

- This is **VERY** advanced modern JS style.

## Task 10 — Real Backend Controller 🔥🔥

Create:

```js
function loginController(
    email = "",
    password = ""
)
```

Rules:

if missing

```js
"Invalid Credentials"
```

else

```js
"Login Success"
```