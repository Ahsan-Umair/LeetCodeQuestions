# 14. Longest Common Prefix

## Problem

Find the longest prefix shared by every string in an array.

## Approach

The shortest string length limits the possible prefix. For each position up to that length, the solution compares the first string's character with the character at the same position in every other string and returns at the first mismatch.

## Where the scan stops

With `["flower", "flow", "flight"]`, the shortest length is `4`. The
strings agree at indices `0` and `1`. At index `2`, `"flight"` has
`i` where the first string has `o`, so the method returns the slice
`"flower"[:2]`, which is `"fl"`.

With `["flower", "flow"]`, every position up to the shortest length
matches, so the method returns `"flow"`. If any string is empty, the
shortest length is zero and the method returns an empty prefix.

## Complexity

- Time: `O(k + S)`, where `k` is the number of strings and `S` is the number of character comparisons. Computing the shortest length takes `O(k)` time.
- Space: `O(k) for the list of `k` string lengths`

## Solution

- [Longest-Common-Prefix.py](./Longest-Common-Prefix.py)
