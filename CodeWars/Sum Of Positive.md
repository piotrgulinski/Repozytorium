# Sum of positive

## Task

You get an array of numbers, return the sum of all of the positives ones.

### Examples

```
[1, -4, 7, 12] => 
1
+
7
+
12
=
20
1+7+12=20
```

---

## Solution

```c
#include <vector>

int positive_sum(const std::vector<int>& vec) {

    int sum = 0;

    for (int number : vec) {
        if (number > 0) {
            sum += number;
        }
    }

    return sum;
}
```
