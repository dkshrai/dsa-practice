# DSA practice

Java solutions to programming exercises, kept as short practice notes rather than production code.

| Problem | Approach |
| --- | --- |
| [Two Sum](1-two-sum/two-sum.java) | One-pass hash map of previously seen values and their indices. For each value, look up the complement before inserting it. |

For example, the Two Sum method returns indices `[0, 1]` for `[2, 7, 11, 15]` with target `9`. The expected time and space complexity are both O(n). The snippet uses the coding-platform `Solution` convention; for standalone compilation, add the relevant Java collection imports and a test harness.

Problem statements and platform-specific conventions remain in the original problem directory.
