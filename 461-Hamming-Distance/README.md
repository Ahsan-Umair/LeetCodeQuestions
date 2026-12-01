# 461. Hamming Distance

## Problem

Given two non-negative integers `x` and `y`, return the Hamming distance between them. The Hamming distance is the number of bit positions where their binary representations differ.

## Approach

1. Convert `x` and `y` to binary strings.
2. Pad the shorter string with leading zeroes so both strings have the same length.
3. Compare corresponding bits and count the positions that differ.

## Worked example

For `x = 1` and `y = 4`, pad `1` to `001` so its rightmost bit lines up
with the rightmost bit of `100`. Padding on the left preserves the value
of `1` and aligns bits with the same place value.

| Place value | `x = 001` | `y = 100` | Different? |
|---:|---:|---:|---|
| 4 | 0 | 1 | Yes |
| 2 | 0 | 0 | No |
| 1 | 1 | 0 | Yes |

The bits at place values `4` and `1` differ, so the Hamming distance is `2`.
Identical numbers have distance `0` because all their bits match.

## Complexity

- **Time:** `O(log(max(x, y)))`
- **Space:** `O(log(max(x, y)))`

The logarithm represents the number of bits needed to represent the larger integer.