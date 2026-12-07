# Day 7 — Implementing Custom map() and filter()

## Custom map

```js
function myMap(arr, callback) {
  const result = [];

  for (let i = 0; i < arr.length; i++) {
    result.push(callback(arr[i], i, arr));
  }

  return result;
}

myMap([1, 2, 3, 4], (num) => num * 2);
// [2, 4, 6, 8]
```

The callback receives:
1. Current element
2. Current index
3. Original array

`map()` stores each callback return value in a new array. It transforms values and normally returns an array with the same length as the input.

- Time: O(n)
- Space: O(n) for the result.

## Custom filter

```js
function myFilter(arr, callback) {
  const result = [];

  for (let i = 0; i < arr.length; i++) {
    if (callback(arr[i], i, arr)) {
      result.push(arr[i]);
    }
  }

  return result;
}

myFilter([1, 2, 3, 4], (num) => num > 2);
// [3, 4]
```

The callback receives the same three arguments. If it returns a truthy value, the original element is added to the result.

- Time: O(n)
- Space: O(n) worst case.

## map() vs filter()

| map() | filter() |
|---|---|
| Transforms each element | Selects elements |
| Stores callback return values | Stores original elements when predicate is truthy |
| Result normally has same length | Result can be shorter |

## Real-world MERN examples

```js
// map: transform API data for a React list
const names = users.map((user) => user.name);

// filter: select active users
const activeUsers = users.filter((user) => user.isActive);

// reduce: calculate a shopping cart total
const total = cartItems.reduce(
  (sum, item) => sum + item.price * item.quantity,
  0
);
```

## Interview explanation

- `map()`: "I use map to transform each element and return a new array containing the callback results."
- `filter()`: "I use filter to select elements based on a condition. It returns the original elements for which the callback returns a truthy value."
- `reduce()`: "I use reduce to accumulate array elements into a single result, such as a number, object, or array."

## Implementation note

These are simplified implementations for dense arrays. Native `map()` and `filter()` also have defined behavior for sparse arrays and additional edge cases.
