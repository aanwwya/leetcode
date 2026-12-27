# remove duplicates from sorted array 
leetcode 26.

remove duplicate numbers from a sorted array without creating a new array. keep one copy of each number and return how many unique numbers are left.

### approach
two pointers

- `i` keeps track of the last unique number.
- `j` goes through the array.
- if both numbers are the same, skip.
- if they're different, move `i` forward and copy `nums[j]` to `nums[i]`.
- return `i + 1`.

### complexity
- time: `o(n)`
- space: `o(1)`


`j` checks, `i` places. only the first `k` elements matter.
