# wildcard-binary-combinations

Prints every binary string that matches a pattern of `0`, `1` and `*`, where each `*` can be either digit.

![Public](https://img.shields.io/badge/visibility-public-green) ![Java](https://img.shields.io/badge/Java-stdin%20program-orange) ![License: MIT](https://img.shields.io/badge/license-MIT-blue)

## What it is

The answer to a Java technical assessment:

> Given an input made of the characters `1`, `0` or `*` (for example `10*00*0`), print every
> possible combination where each `*` is replaced with `0` or `1`.

```text
input  > 10*10*0
output > 1001000, 1001010, 1011000, 1011010

input  > *0
output > 00, 10
```

How the solution works (`JavaProblemFix.java`):

1. Reads lines from standard input until it ends.
2. For each line, records the position of every `*`. With `k` asterisks there are `2^k`
   combinations.
3. Counts `n` from `0` to `2^k - 1`, writes `n` in binary padded to `k` digits, and puts those
   digits in the asterisk positions, so the combinations come out in ascending order.
4. Prints one combination per line. The counting step is a recursive call per combination.

## Stack

- Java (standard library only, no build tool)

## Getting started

```bash
javac JavaProblemFix.java
echo "10*10*0" | java JavaProblemFix
```

```text
1001000
1001010
1011000
1011010
```

Run `java JavaProblemFix` without a pipe to type patterns by hand, one per line (end with Ctrl+D,
or Ctrl+Z then Enter on Windows).

Known limits of the original code, kept as written: a line with no `*` throws an exception, and
since it recurses once per combination, patterns with many asterisks can overflow the stack.

## History

Written in April 2014 as a Java development assessment test, originally named `JavaInputTest`.

## Status

Finished; kept as written in 2014.

## License

[MIT](LICENSE)
