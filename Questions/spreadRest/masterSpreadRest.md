# SPREAD / REST MASTER TASK 🔥

You’ll practice:

- array cloning
- object cloning
- merging
- immutable updates
- rest parameters
- React-style updates

---

## Task 1 — Copy Array

```js
const numbers = [1,2,3];
```

- Create **COPY** using spread.

Expected:

```js
[1,2,3]
```

but new array reference.

## Task 2 — Merge Arrays

```js
const arr1 = [1,2];
const arr2 = [3,4];
```

- Merge both arrays.

Expected:

```js
[1,2,3,4]
```

## Task 3 — Add New Item (React Style) 🔥

```js
const users = ["Ali","Malik"];
```

Add:

```js
"Haseeb"
```

**WITHOUT** mutating original array.

## Task 4 — Copy Object

```js
const user = {
name:"Malik",
age:22
};
```

Create copied object.

## Task 5 — Update Object (React State Style) 🔥

- Using same object:

Update:

```js
age → 25
```

**WITHOUT** mutating original object.

## Task 6 — Merge Objects

```js
const user = {
name:"Malik"
};
```

```js
const extra = {
role:"admin"
};
```

Merge both objects.

## Task 7 — Rest Parameters 🔥

Create function:

```js
function total(...numbers)
```

Return:

```js
total sum
```

Example:

```js
total(1,2,3)
```

Expected:

```js
6
```

## Task 8 — Destructuring + Rest 🔥

```js
const colors = ["red","blue","green","black"];
```

Extract:

```js
first color
remaining colors
```

Expected:

```js
red
["blue","green","black"]
```

## Task 9 — Real React State Update 🔥🔥

```js
const todos = [
{id:1, completed:false},
{id:2, completed:false}
];
```

Update:

```js
id:2 → completed:true
```

**WITHOUT** mutating original array.

## Task 10 — Real Backend Request 🔥

```js
const reqBody = {
email:"user@gmail.com",
password:"12345",
role:"admin"
};
```

Extract:

```js
email
```

Store remaining fields inside:

- rest

React state updates use:

- spread operator

ALL the time.

This is **CORE** React thinking.
