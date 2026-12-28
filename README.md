# DSA practice

Java solutions to programming exercises, kept as short practice notes rather than production code.

| Problem | Approach |
| --- | --- |
| [Two Sum](1-two-sum/two-sum.java) | One-pass hash map of previously seen values and their indices. For each value, look up the complement before inserting it. |

For example, the Two Sum method returns indices `[0, 1]` for `[2, 7, 11, 15]` with target `9`. The expected time and space complexity are both O(n). The snippet uses the coding-platform `Solution` convention; it includes the imports needed for standalone compilation. To compile the existing solution locally (JDK required):

```sh
build_dir=$(mktemp -d)
javac -d "$build_dir" 1-two-sum/two-sum.java
```

This checks compilation; a separate driver is needed to execute the method locally. Useful cases to try are duplicates (`[3, 3]`, target `6` gives `[0, 1]`) and negative numbers (`[-3, 4, 3]`, target `0` gives `[0, 2]`).

Problem statements and platform-specific conventions remain in the original problem directory.
