# 1071. Greatest Common Divisor of Strings

**Difficulty:** Easy
**Language:** PHP
**Link:** https://leetcode.com/problems/greatest-common-divisor-of-strings/
**Status:** I had the starting idea, then finished it with help

---

## Problem

For two strings `s` and `t`, we say **"t divides s"** if `s = t + t + ... + t` (that is, `t` joined to itself one or more times).

Given two strings `str1` and `str2`, return the **largest** string `x` that divides **both** `str1` and `str2`. If there is none, return `""`.

| Input | Output |
|---|---|
| `str1 = "ABCABC"`, `str2 = "ABC"` | `"ABC"` |
| `str1 = "ABABAB"`, `str2 = "ABAB"` | `"AB"` |
| `str1 = "LEET"`, `str2 = "CODE"` | `""` |

---

## My first idea

Find the **shorter** string, then **divide** the longer string by it, and check whether the short one fits into the long one exactly.

```php
$len = strlen($short);

$isRepeat = strlen($long) % $len === 0
    && str_repeat($short, strlen($long) / $len) === $long;
```

### How the check works

1. `strlen($long) % $len === 0` checks that the long length divides evenly by the short length. `%` gives the remainder, so `6 % 3 = 0` passes and `5 % 3 = 2` fails.
2. `str_repeat($short, strlen($long) / $len) === $long` repeats the short string that many times and checks that it builds the long string exactly. `str_repeat("ABC", 2)` gives `"ABCABC"`.
3. `&&` short-circuits: if step 1 is false, step 2 never runs.

Step 2 is needed too. `"ABCXYZ"` passes step 1 (`6 % 3 = 0`), but `"ABCABC" !== "ABCXYZ"`.

### Where this idea falls short

It only checks whether the short string divides the long one. The answer can be **shorter than both strings**. For `"ABABAB"` and `"ABAB"` the answer is `"AB"`, and neither input is the answer.

---

## Solution 1: brute force (extends my idea)

Try every length from the shortest string's length down to 1. Return the first block that divides **both** strings.

```php
class Solution {

    /**
     * @param String $str1
     * @param String $str2
     * @return String
     */
    function gcdOfStrings($str1, $str2) {
        $len1 = strlen($str1);
        $len2 = strlen($str2);

        for ($len = min($len1, $len2); $len > 0; $len--) {
            // The length must divide both string lengths evenly
            if ($len1 % $len !== 0 || $len2 % $len !== 0) {
                continue;
            }

            $x = substr($str1, 0, $len);

            // Same repeat check as my first idea, run on both strings
            if (str_repeat($x, $len1 / $len) === $str1 &&
                str_repeat($x, $len2 / $len) === $str2) {
                return $x;
            }
        }
        return "";
    }
}
```

**Time:** O(min(n, m) × (n + m)) **Space:** O(n + m)

---

## Solution 2: optimal (gcd trick)

```php
class Solution {

    /**
     * @param String $str1
     * @param String $str2
     * @return String
     */
    function gcdOfStrings($str1, $str2) {
        // If no common block exists, the two join orders give different strings
        if ($str1 . $str2 !== $str2 . $str1) {
            return "";
        }

        // The answer is the first gcd(len1, len2) characters
        $len = $this->gcd(strlen($str1), strlen($str2));
        return substr($str1, 0, $len);
    }

    private function gcd($a, $b) {
        while ($b !== 0) {
            [$a, $b] = [$b, $a % $b];
        }
        return $a;
    }
}
```

**Time:** O(n + m) **Space:** O(n + m)

### Step 1: `$str1 . $str2 !== $str2 . $str1`

If both strings are built from the same block `x`, joining them in either order gives the same string:

- `"ABCABC" . "ABC"` = `"ABCABCABC"`
- `"ABC" . "ABCABC"` = `"ABCABCABC"` ✅ same, so a common block exists

If they don't share a block, the two orders differ:

- `"LEET" . "CODE"` = `"LEETCODE"`
- `"CODE" . "LEET"` = `"CODELEET"` ❌ different, so return `""`

### Step 2: gcd of the lengths

Once we know a common block exists, the **largest** one has length `gcd(len1, len2)`. The block length must divide both lengths evenly, and the greatest common divisor is the biggest number that does.

- `"ABABAB"` (6) and `"ABAB"` (4): `gcd(6, 4) = 2`, so the answer is `substr("ABABAB", 0, 2)` = `"AB"`

### `gcd()` helper (Euclid's algorithm)

Replace `(a, b)` with `(b, a % b)` until `b` is 0:

```
gcd(6, 4) → (4, 6 % 4 = 2) → (2, 4 % 2 = 0) → answer 2
```

---

## Test cases

| str1 | str2 | Same both orders? | gcd of lengths | Output |
|---|---|---|---|---|
| `ABCABC` | `ABC` | ✅ | gcd(6, 3) = 3 | `"ABC"` |
| `ABABAB` | `ABAB` | ✅ | gcd(6, 4) = 2 | `"AB"` |
| `LEET` | `CODE` | ❌ | – | `""` |
| `AAAA` | `AA` | ✅ | gcd(4, 2) = 2 | `"AA"` |

---

## What I learned

- `%` (modulo) checks whether one length divides another evenly.
- `str_repeat()` builds a repeated string to compare against.
- `&&` short-circuits, so the cheap check goes first.
- **Key insight:** the answer must divide **both** strings, so it can be shorter than either one. That leads to the gcd of the lengths.
- **Trick:** `a . b === b . a` tells you whether two strings share a common block.

## Revisit

- [ ] Solve again without looking, 2–3 days from now
- [ ] Related: 459. Repeated Substring Pattern
- [ ] Related: 1979. Find Greatest Common Divisor of Array
