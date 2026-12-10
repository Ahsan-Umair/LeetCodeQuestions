# 58. Length of Last Word

## Problem

Return the length of the final word in a string that may contain trailing spaces.

## Approach

The index moves backward past trailing spaces, then continues backward while counting characters until another space or the beginning of the string is reached.

## Worked example

For `s = "a blue  "`, the index starts at `7`. The first loop skips the
spaces at indices `7` and `6`, leaving the index at `5` on the final `e`.
The second loop counts `e`, `u`, `l`, and `b`, then stops at the space
at index `1`. The returned count is `4`.

For a single word such as `"blue"`, the second loop reaches index `-1`.
The boundary check runs before indexing the string, so counting stops
at the beginning.

## Complexity

- Time: `O(n)`
- Space: `O(1)`

## Solution

- [Length-of-Last-Word.py](./Length-of-Last-Word.py)
