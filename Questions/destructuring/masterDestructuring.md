# **DESTRUCTURING** MASTER TASK 🔥

You’ll practice:

- object destructuring
- array destructuring
- nested destructuring
- renaming
- default values
- real MERN/backend logic

---

# Task 1 — Basic Object Destructuring

```js
const user = {
name:"Malik",
age:22
};
```

Extract:

```js
name
age
```

Then print them.

## Task 2 — Rename Variables

- Using same object:

Rename:

```js
name → username
```

Expected:

```js
const { name: username } = user;
```

## Task 3 — Default Values

```js
const user = {
name:"Ali"
};
```

Destructure:

```js
name
role
```

If role missing:

```js
"default role = user"
```

## Task 4 — Array Destructuring

```js
const colors = ["red","blue","green"];
```

Extract:

```js
red
blue
```

using destructuring.

## Task 5 — Skip Values

- Using same array:

Extract ONLY:

```js
green
```

## Task 6 — Nested Object Destructuring 🔥

```js
const user = {
    name:"Malik",
    address:{
        city:"Islamabad",
        country:"Pakistan"
    }
};
```

Extract:

```js
city
```

directly.

## Task 7 — Array of Objects 🔥

```js
const users = [
{name:"Ali"},
{name:"Malik"}
];
```

Inside:

```js
map()
```

- use destructuring to get names.

## Task 8 — Function Parameter Destructuring 🔥

Create function:

```js
function printUser({name, age})
```

Print:

```js
Malik 22
```

This is **VERY** important for:

- React props
- Express req.body

## Task 9 — Real Backend Style 🔥

```js
const req = {
body:{
email:"user@gmail.com",
password:"12345"
}
};
```

Destructure:

```js
email
password
```

This simulates:

- Express.js
- req.body

## Task 10 — Real React Props Style 🔥

Create:

```js
function Card({title, price})
```

Print:
```js
Laptop - $2000
```

This is **EXACT** React props style.

## Task 11 — Nested Array Destructuring 🔥🔥

```js
const numbers = [1, [2, 3]];
```

Extract:

```js
2
3
```

using destructuring.
