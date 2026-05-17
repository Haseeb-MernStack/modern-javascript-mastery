# **OPTIONAL CHAINING** MASTER TASK 🔥

You’ll practice:

- safe object access
- nested objects
- arrays
- functions
- backend API responses
- React-style safety

---

## Task 1 — Basic Optional Chaining

```js
const user = {
    name:"Malik"
};
```

Safely print:

```js
user?.name
```

## Task 2 — Missing Property

- Using same object:

Safely print:

```js
user?.email
```

**WITHOUT** crash.

## Task 3 — Nested Object 🔥

```js
const user = {
    profile:{
        email:"user@gmail.com"
    }
};
```

Safely print email.

## Task 4 — Deep Nested Object 🔥

```js
const user = {
    address:{
    city:{
        name:"Islamabad"
    }
  }
};
```

Safely print:

```js
city name
```

using:

```js
?.
```

## Task 5 — Array Optional Chaining

```js
const users = [
    {
    name:"Ali"
    },
    {
    name:"Malik"    
    }
];
```

Safely print:

```js
users?.[0]?.name
```

## Task 6 — Function Optional Chaining 🔥

Create:

```js
const user = {
    login(){
    console.log("Logged In");
    }
};
```

Safely call:

```js
user.login?.()
```

## Task 7 — Real Backend API Response 🔥

```js
const response = {
    success:true,
    data:{
        user:{
            email:"admin@gmail.com"
        }
    }
};
```

Safely print:

```js
email
```

## Task 8 — Missing API Data 🔥

```js
const response = {};
```

Safely access:

```js
response?.data?.user?.email
```

**WITHOUT** crashing.

## Task 9 — React Props Style 🔥

Create:

```js
function Card(props)
```

Safely print:

```js
props?.title
```

## Task 10 — Real MERN Dashboard 🔥🔥

```js
const dashboard = {
    stats:{
    users:120
   }
};
```

Safely print:

```js
users
revenue
```

Even if revenue does not exist.
