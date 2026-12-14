# 1480. Running Sum of 1d Array

**Difficulty:** Easy
**Language:** PHP
**Link:** https://leetcode.com/problems/running-sum-of-1d-array/
**Loop practice:** `for` (index / look back with `$i - 1`)
**Status:** 🔸 Close: right loop and idea, two bugs fixed with help

---

## Problem

Given an array `nums`, return its running sum, where `runningSum[i] = nums[0] + nums[1] + ... + nums[i]`.

| Input | Output |
|---|---|
| `[1,2,3,4]` | `[1,3,6,10]` |
| `[1,1,1,1,1]` | `[1,2,3,4,5]` |
| `[3,1,2,10,1]` | `[3,4,6,16,17]` |

---

## My attempt

```php
<?php
$x = [1,2,3,4]; // input
// output [1,3,6,10]

$y = [];
echo 'count = '.count($x).PHP_EOL;
for($i=1;$i < count($x);$i++)
{
    echo 'i = '.$i.PHP_EOL;
    echo '$x[$i] = '.$x[$i].PHP_EOL;
    echo '$x[$i-1] = '.$x[$i-1].PHP_EOL;
    $y[] = $x[$i] +$x[$i-1];
}
print_r($y);
?>
```

**My output:** `[3, 5, 7]` ❌ **Expected:** `[1, 3, 6, 10]`

### What I got right

- Picked a `for` loop starting at `$i = 1`
- Used `$i - 1` to look at the previous position
- Debugged with `echo` lines

### Bug 1: added the original numbers, not the running total

`$x` never changes, so each round added two neighbours from the **original** array:

| `$i` | My calculation | What it should be |
|---|---|---|
| 1 | `$x[1] + $x[0]` = 2 + 1 = **3** | 2 + 1 = **3** ✅ |
| 2 | `$x[2] + $x[1]` = 3 + 2 = **5** | 3 + **3** = **6** (the running total so far) |
| 3 | `$x[3] + $x[2]` = 4 + 3 = **7** | 4 + **6** = **10** |

I needed the **previous result**, not the previous input. That value is in `$y`, not `$x`.

### Bug 2: the first number was missing

The loop starts at `$i = 1`, so `$x[0]` never went into `$y`. My output had 3 numbers instead of 4.

---

## Smallest fix to my code

```php
<?php
$x = [1,2,3,4]; // input
// output [1,3,6,10]

$y = [$x[0]];                        // fix 2: start $y with the first number

for ($i = 1; $i < count($x); $i++) {
    $y[] = $x[$i] + $y[$i - 1];      // fix 1: add the previous RESULT ($y), not $x
}
print_r($y);
?>
```

Output: `[1, 3, 6, 10]` ✅

### Trace

| `$i` | `$x[$i]` | `$y[$i-1]` | New value | `$y` after |
|---|---|---|---|---|
| start | – | – | – | `[1]` |
| 1 | 2 | 1 | 3 | `[1, 3]` |
| 2 | 3 | 3 | 6 | `[1, 3, 6]` |
| 3 | 4 | 6 | 10 | `[1, 3, 6, 10]` |

---

## Solution 1: in place (LeetCode format)

```php
class Solution {

    /**
     * @param Integer[] $nums
     * @return Integer[]
     */
    function runningSum($nums) {
        for ($i = 1; $i < count($nums); $i++) {
            $nums[$i] += $nums[$i - 1];
        }
        return $nums;
    }
}
```

`$nums[$i - 1]` already holds the running total, because the previous round updated it. The first number stays as it is.

| `$i` | Calculation | Array after |
|---|---|---|
| start | – | `[1, 2, 3, 4]` |
| 1 | 2 + 1 = 3 | `[1, 3, 3, 4]` |
| 2 | 3 + 3 = 6 | `[1, 3, 6, 4]` |
| 3 | 4 + 6 = 10 | `[1, 3, 6, 10]` |

**Time:** O(n) **Space:** O(1)

## Solution 2: with a `$sum` variable

```php
function runningSum($nums) {
    $sum = 0;
    $result = [];

    foreach ($nums as $num) {
        $sum += $num;          // add the current number to the total
        $result[] = $sum;      // store the total so far
    }
    return $result;
}
```

**Time:** O(n) **Space:** O(n)

---

## Common mistakes

```php
// ❌ Starting at 0: $nums[-1] doesn't exist (warning in PHP)
for ($i = 0; $i < count($nums); $i++) {
    $nums[$i] += $nums[$i - 1];
}

// ❌ Adding without assigning: the array never changes
for ($i = 1; $i < count($nums); $i++) {
    $nums[$i] + $nums[$i - 1];
}
```

---

## What I learned

- **Prefix sum:** each position stores the total of everything up to that point.
- Look back at the **previous result**, not the previous input.
- When a loop starts at `$i = 1`, decide what happens to element `0`.
- Check that the output length matches the input length.
- **Before coding, work out 2–3 steps by hand.** Writing "3 + 3 = 6" shows right away that the second 3 is the total so far.

## Revisit

- [ ] Solve again from memory, 2–3 days from now
- [ ] Related: 724. Find Pivot Index
- [ ] Related: 303. Range Sum Query - Immutable
