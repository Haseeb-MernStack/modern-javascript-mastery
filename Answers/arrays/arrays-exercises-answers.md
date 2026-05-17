# Arrays — Sample Solutions

Solution for exercise 1 (Unique counts)

JavaScript sample implementation:

```js
function countOccurrences(arr) {
  const counts = new Map();
  for (const v of arr) {
    const key = String(v);
    counts.set(key, (counts.get(key) || 0) + 1);
  }
  // convert to plain object with original types where possible
  const out = {};
  for (const [k, v] of counts) out[k] = v;
  return out;
}

// Example
console.log(countOccurrences(['a','b','a',2,2,'b']));
// { '2': 2, a: 2, b: 2 }
```

Notes
- `Map` is used to avoid collisions; keys are stringified for object output.
- For strict typing (numbers vs strings) you can keep the Map and return it directly.

More solutions can be added under `Answers/` corresponding to each exercise file.
