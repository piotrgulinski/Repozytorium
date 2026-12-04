# Array plus array

## Task

I'm new to coding and now I want to get the sum of two arrays... Actually the sum of all their elements. I'll appreciate for your help.

P.S. Each array includes only integer numbers. Output is a number too.

---

## Solution

```cpp
#include <vector>

int arrayPlusArray(std::vector<int> a, std::vector<int> b) {
    int sum = 0;

    for (int number : a) {
        sum += number;
    }

    for (int number : b) {
        sum += number;
    }

    return sum;
}
```
