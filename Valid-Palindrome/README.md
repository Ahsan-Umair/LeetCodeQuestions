# 125. Valid Palindrome — Two Pointers

## Problem

Determine whether a string is a palindrome after ignoring non-alphanumeric characters and letter case.

## Approach

The solution first builds a lowercase list of alphanumeric characters. Two pointers then compare characters from the beginning and end, moving inward until a mismatch is found or the pointers meet.

## What gets compared

For `s = "A, b! a"`, the first pass keeps the letters and lowercases them,
producing `['a', 'b', 'a']`. The pointers compare the two `a` values and
move inward. When both reach the middle `b`, it matches itself and the
pointers cross. The method returns `True`.

Digits are alphanumeric, so `"0P"` becomes `['0', 'p']` and returns `False`
on the first comparison. If the input is `"! "`, the cleaned list is empty.
The right pointer starts at `-1`, so the loop never runs and the method
returns `True`.

## Complexity

- Time: `O(n)`
- Space: `O(n)`

## Solution

- [Valid-Palindrome.py](./Valid-Palindrome.py)
