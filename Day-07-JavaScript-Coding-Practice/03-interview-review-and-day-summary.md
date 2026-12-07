# Day 7 — Interview Review and Summary

## Coding problems completed

1. Remove duplicates from an array.
2. Count the frequency of array elements.
3. Find the second-largest distinct number without sorting.
4. Flatten a nested array using recursion.
5. Group objects by a property without reduce().
6. Implement a custom map().
7. Implement a custom filter().

## Key concepts revised

- Array iteration and membership checks
- Object-based frequency counting
- Single-pass maximum tracking
- Recursion and `Array.isArray()`
- Grouping records by a key
- Callback functions and callback arguments
- Transformation (`map`) vs selection (`filter`) vs accumulation (`reduce`)

## Complexity quick reference

| Problem | Time | Extra space |
|---|---:|---:|
| Remove duplicates with includes | O(n²) | O(n) |
| Frequency count | O(n) average | O(k) |
| Second-largest distinct value | O(n) | O(1) |
| Flatten nested array | O(n) | O(n) output + recursion stack |
| Group objects | O(n) average | O(n) |
| Custom map | O(n) | O(n) |
| Custom filter | O(n) | O(n) worst case |

## English interview answer: map, filter, reduce

"`map()` is used to transform each element and returns a new array. `filter()` selects elements based on a condition and returns the matching original elements. `reduce()` accumulates array elements into a single result, such as a number, object, or array.

In a MERN application, I use map to transform data for React rendering, filter to search or select records, and reduce to calculate shopping-cart totals or group API data."

## Improvement checklist

- [ ] Declare variables with `const` or `let`.
- [ ] Return values from reusable functions.
- [ ] Test empty input, negative values, duplicates, and edge cases.
- [ ] Explain the approach before writing code.
- [ ] State time and space complexity.
- [ ] Explain the solution clearly in English.

## Day 7 outcome

Seven coding exercises completed, including recursion, object grouping, and custom array methods. The next session is Day 8: a JavaScript mock interview with one question at a time, covering concepts, output prediction, coding, and practical MERN scenarios.
