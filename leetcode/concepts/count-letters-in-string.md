# Count Letters in a String (frequency counter)

**Language:** PHP
**Type:** Concept / pattern (not a single LeetCode problem)
**Used in:** 242. Valid Anagram, 387. First Unique Character in a String, 1189. Maximum Number of Balloons

---

## Goal

Count how many times each letter appears in `"aaaaeert"`.

Expected result:

| Letter | Count |
|---|---|
| a | 4 |
| e | 2 |
| r | 1 |
| t | 1 |

---

## Quick way: built-in functions

```php
<?php
$str = "aaaaeert";

$counts = array_count_values(str_split($str));
print_r($counts);
```

**Output:**
```
Array
(
    [a] => 4
    [e] => 2
    [r] => 1
    [t] => 1
)
```

- `str_split($str)` turns the string into an array of letters: `['a','a','a','a','e','e','r','t']`
- `array_count_values()` counts how many times each value appears in that array.

---

## By hand: array as a counter (the LeetCode pattern)

```php
<?php
$str = "aaaaeert";
$counts = [];

for ($i = 0; $i < strlen($str); $i++) {
    $ch = $str[$i];

    if (isset($counts[$ch])) {
        $counts[$ch]++;      // seen before: add 1
    } else {
        $counts[$ch] = 1;    // first time: start at 1
    }
}

print_r($counts);
```

### How it works

1. `$counts` is an array where each **key** is a letter and each **value** is how many times it appears.
2. The loop goes through the string one letter at a time with `$str[$i]`. This works because `for` reads a string by index. `foreach` does **not** work on a string, which was the bug in my 1768 code.
3. `isset()` checks whether the letter is already in `$counts`. If it is, add 1. If not, start it at 1.

### Step by step

| Letter | `$counts` after this step |
|---|---|
| a | `[a=>1]` |
| a | `[a=>2]` |
| a | `[a=>3]` |
| a | `[a=>4]` |
| e | `[a=>4, e=>1]` |
| e | `[a=>4, e=>2]` |
| r | `[a=>4, e=>2, r=>1]` |
| t | `[a=>4, e=>2, r=>1, t=>1]` |

**Time:** O(n) **Space:** O(k), where k is the number of different letters

---

## Related helpers

```php
$str = "aaaaeert";

// Count of one letter only
echo substr_count($str, 'a');   // 4

// Total number of letters
echo strlen($str);              // 8

// Print as "a4e2r1t1"
$counts = array_count_values(str_split($str));
$result = '';
foreach ($counts as $ch => $n) {
    $result .= $ch . $n;
}
echo $result;                   // a4e2r1t1
```

---

## What I learned

- An array with letters as **keys** and counts as **values** is a frequency counter. It's one of the most common LeetCode patterns.
- `array_count_values(str_split($str))` does it in one line.
- Loop over a string with `for` and `$str[$i]`, not `foreach`.
- `isset()` checks whether a key exists before adding to it.

## Practice next

- [ ] 242. Valid Anagram
- [ ] 387. First Unique Character in a String
- [ ] 1189. Maximum Number of Balloons
