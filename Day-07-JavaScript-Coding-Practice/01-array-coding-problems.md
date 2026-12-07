# Day 7 — JavaScript Array Coding Practice

## 1. Remove duplicates while preserving order

```js
function removeDuplicates(arr) {
  const result = [];

  for (let i = 0; i < arr.length; i++) {
    if (!result.includes(arr[i])) {
      result.push(arr[i]);
    }
  }

  return result;
}

removeDuplicates([1, 2, 3, 2, 4, 1, 5]);
// [1, 2, 3, 4, 5]
```

- `includes()` checks whether an element is already in the result.
- Time: O(n²) worst case because each `includes()` may scan the result.
- Space: O(n).

## 2. Frequency count

```js
function frequencyCount(numbers) {
  const freq = {};

  for (let i = 0; i < numbers.length; i++) {
    const num = numbers[i];
    freq[num] = (freq[num] || 0) + 1;
  }

  return freq;
}

frequencyCount([1, 2, 2, 3, 1, 1, 4, 2]);
// { 1: 3, 2: 3, 3: 1, 4: 1 }
```

- Use an object to store each number's count.
- Time: O(n) average.
- Space: O(k), where k is the number of distinct values.

## 3. Second-largest distinct number

```js
function secondLargestNumber(numbers) {
  let largest = -Infinity;
  let secondLargest = -Infinity;

  for (let i = 0; i < numbers.length; i++) {
    const num = numbers[i];

    if (num > largest) {
      secondLargest = largest;
      largest = num;
    } else if (num > secondLargest && num !== largest) {
      secondLargest = num;
    }
  }

  return secondLargest === -Infinity ? null : secondLargest;
}

secondLargestNumber([10, 5, 20, 8, 20, 15]);
// 15
```

- Does not sort the array.
- Handles negative values and duplicate largest values.
- Returns `null` if there is no second distinct value.
- Time: O(n); space: O(1).

## 4. Flatten a nested array using recursion

```js
function flatten(arr) {
  const result = [];

  function helper(input) {
    for (let i = 0; i < input.length; i++) {
      if (Array.isArray(input[i])) {
        helper(input[i]);
      } else {
        result.push(input[i]);
      }
    }
  }

  helper(arr);
  return result;
}

flatten([1, [2, 3], [4, [5, 6]], 7]);
// [1, 2, 3, 4, 5, 6, 7]
```

- `Array.isArray()` detects nested arrays.
- Recursion processes arrays at any nesting depth.
- Keep the result array inside the outer function so each call gets a fresh result.
- Time: O(n), where n is the total number of values visited.
- Space: O(n) for output, plus recursion stack.

## 5. Group objects by a property

```js
function groupUsersByRole(users) {
  const grouped = {};

  for (let i = 0; i < users.length; i++) {
    const user = users[i];
    const role = user.role;

    if (!grouped[role]) {
      grouped[role] = [];
    }

    grouped[role].push(user);
  }

  return grouped;
}
```

- Initialize a group array the first time a role appears.
- Push each user into the matching role group.
- Time: O(n) average; space: O(n).

## Common interview mistakes

- Declare every variable with `const` or `let`; avoid accidental globals.
- Return a result from reusable functions instead of only logging it.
- Test empty arrays, negative numbers, duplicates, and missing second-largest values.
- State complexity and explain why it applies.
