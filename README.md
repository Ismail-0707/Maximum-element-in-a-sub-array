# Maximum Element in Every Subarray of Size K

## Problem Statement
Given an array of integers and an integer `k`, find the maximum element in every contiguous subarray of size `k`.

---

## Example

### Input
```text
6
1 2 3 1 4 5
3
```

### Output
```text
3 3 4 5
```

---

## Approach

This solution uses the **Brute Force Sliding Window** technique.

### Steps
1. Traverse every possible window of size `k`.
2. For each window:
   - Find the maximum element by checking all elements inside the window.
3. Store the maximum value in a result array.
4. Print the result array.

---

## Java Code

```java
import java.io.*;
import java.util.*;

public class Solution 
{

    public static void main(String[] args) 
    {

        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();

        int[] a = new int[n];

        for(int i = 0; i < n; i++) 
        {
            a[i] = sc.nextInt();
        }

        int k = sc.nextInt();

        int[] b = new int[n - k + 1];

        for(int i = 0; i <= n - k; i++) 
        {

            int largest = a[i];

            for(int j = i; j < i + k; j++) 
            {
                largest = Math.max(largest, a[j]);
            }

            b[i] = largest;
        }

        for(int i = 0; i < b.length; i++) 
        {
            System.out.print(b[i] + " ");
        }
    }
}
```

---

## Complexity Analysis

### Time Complexity
```text
O(n * k)
```

For every window, we traverse `k` elements.

### Space Complexity
```text
O(n - k + 1)
```

Extra space is used for the result array.

---

## Key Concept

A sliding window of size `k` moves from left to right across the array, and the maximum element is calculated for each window.
