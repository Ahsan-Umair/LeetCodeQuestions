# 136. Single Number

## Problem

Every array value appears twice except one. Return the value that appears once.

## Approach

All values are combined with bitwise XOR. Equal pairs cancel because `x XOR x = 0`, leaving only the unpaired value.

## Worked example

For `nums = [4, 1, 2, 1, 2]`, the running XOR takes these values:

| Value read | Running XOR |
|---|---:|
| Start | 0 |
| 4 | 4 |
| 1 | 5 |
| 2 | 7 |
| 1 | 6 |
| 2 | 4 |

XOR can be regrouped and reordered, so pairs cancel even when their
elements are separated. Starting at zero works because `0 XOR x = x`.

## Complexity

- Time: `O(n)`
- Space: `O(1)`

## Solution

- [Single-Number.py](./Single-Number.py)
