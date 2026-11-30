# 268. Missing Number

## Problem

An array contains distinct numbers from `0` through `n` with one value missing. Return the missing value.

## Approach

The expected sum of `0...n` is computed with the arithmetic-series formula. Subtracting the actual array sum leaves the missing number.

## Worked example

For `nums = [3, 0, 1]`, the array length is `3`, so the complete range
would be `[0, 1, 2, 3]`. Its sum is `3 * 4 // 2 = 6`. The given values
sum to `4`, so the missing value is `6 - 4 = 2`.

Every value in the complete range contributes once to the expected sum.
Subtracting the actual sum cancels each present value, regardless of the
array's order. The same formula handles both endpoints. For `[1]` it
returns `0`, and for `[0]` it returns `1`.

## Complexity

- Time: `O(n)`
- Space: `O(1)`

## Solution

- [268-MissingNumber.py](./268-MissingNumber.py)
