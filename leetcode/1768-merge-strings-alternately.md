# 1768. Merge Strings Alternately

**Difficulty:** Easy
**Language:** PHP
**Link:** https://leetcode.com/problems/merge-strings-alternately/
**Status:** Solved on my own ✅ (then compared with a cleaner version)

---

## Problem

Given two strings `word1` and `word2`, merge them by adding letters in alternating order, starting with `word1`. If one string is longer, add its extra letters to the end of the merged string.

| Input | Output |
|---|---|
| `word1 = "abc"`, `word2 = "pqr"` | `"apbqcr"` |
| `word1 = "ab"`, `word2 = "pqrs"` | `"apbqrs"` |
| `word1 = "abcd"`, `word2 = "pq"` | `"apbqcd"` |

---

## My approach: even/odd index slots

**Idea:** put every letter of `word1` at an **even** index (0, 2, 4, …) and every letter of `word2` at an **odd** index (1, 3, 5, …). Then sort by index and the letters come out alternating.

### My original code

```php
function mergeAlternately($word1, $word2) {
    $returnarray = [];

    $i = 0;
    foreach ($word1 as $ch) {
        $returnarray[$i] = $ch;
        $i += 2;              // 0, 2, 4
    }

    $k = 1;
    foreach ($word2 as $ch) {
        $returnarray[$k] = $ch;
        $k += 2;              // 1, 3, 5
    }

    ksort($returnarray);      // sorts in place; don't assign the result
    return $returnarray;
}
```

### Two bugs to fix

1. **A string can't be looped with `foreach` in PHP.** `foreach ("abc" as $ch)` gives a warning (`foreach() argument must be of type array|object`) and loops zero times. Turn the string into an array of characters first with `str_split($word1)`.
2. **It returns an array, but the problem wants a string.** Join the array with `implode('', $returnarray)`.

### Fixed version of my approach

```php
function mergeAlternately($word1, $word2) {
    $returnarray = [];

    $i = 0;
    foreach (str_split($word1) as $ch) {
        $returnarray[$i] = $ch;
        $i += 2;              // 0, 2, 4, ...
    }

    $k = 1;
    foreach (str_split($word2) as $ch) {
        $returnarray[$k] = $ch;
        $k += 2;              // 1, 3, 5, ...
    }

    ksort($returnarray);      // order by index: 0, 1, 2, 3, ...
    return implode('', $returnarray);
}
```

### Why it handles unequal lengths

Gaps in the indexes don't matter, because `ksort` only cares about order.

`word1 = "ab"`, `word2 = "pqrs"`:

| Index | 0 | 1 | 2 | 3 | 5 | 7 |
|---|---|---|---|---|---|---|
| Letter | a | p | b | q | r | s |

Result: `"apbqrs"` ✅

**Time:** O((n + m) log(n + m)), because of the sort. **Space:** O(n + m)

---

## Cleaner version: one loop, no sort

```php
function mergeAlternately(string $word1, string $word2): string {
    $max = max(strlen($word1), strlen($word2));
    $merged = '';

    for ($i = 0; $i < $max; $i++) {
        if (isset($word1[$i])) $merged .= $word1[$i];
        if (isset($word2[$i])) $merged .= $word2[$i];
    }

    return $merged;
}
```

### How it works

1. `$max` is the length of the longer string, so the loop reaches every letter.
2. At each position `$i`, take the letter from `word1`, then the letter from `word2`.
3. `isset($word1[$i])` checks that the position exists. When the shorter string runs out, it is skipped and the longer string adds the rest.
4. `.=` appends to the string, so no array or sort is needed.

**Time:** O(n + m) **Space:** O(n + m)

---

## Comparing the two

| | My approach (index slots) | Cleaner version (single loop) |
|---|---|---|
| Idea | Place letters at even/odd indexes, then sort | Walk both strings together |
| Loops | 2 loops + a sort | 1 loop |
| Time | O((n + m) log(n + m)) | O(n + m) |
| Unequal lengths | ✅ handled by index gaps | ✅ handled by `isset` |
| Returns a string | needs `implode` | builds the string directly |

---

## Test cases

| word1 | word2 | Expected |
|---|---|---|
| `abc` | `pqr` | `apbqcr` |
| `ab` | `pqrs` | `apbqrs` |
| `abcd` | `pq` | `apbqcd` |
| `a` | `z` | `az` |

---

## What I learned

- My even/odd index idea was correct and works for unequal lengths.
- PHP strings aren't arrays for `foreach`. Use `str_split()`, or loop by index with `$str[$i]`.
- Read the return type carefully. The problem wants a string, so join with `implode()`.
- `ksort()` sorts **in place** and returns `true`, so don't assign its result.
- When two lists line up by position, one loop over the longer length is usually simpler than sorting.

## Revisit

- [ ] Write the single-loop version from memory
- [ ] Related: 1071. Greatest Common Divisor of Strings
