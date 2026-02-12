Related to [[Concept Rotation]] Concept.

### Explanation of Breaks

1. **Definition**: A "break" occurs when the previous element is greater than the current element.

2. **Base Condition**: If `nums[i-1] > nums[i]`, it indicates a potential rotation point.
3. **CONDITION TO BE REMEMBERED:** 
    if `nums[n-1] > nums[0]` then breaks++

### Example

Consider the array: `[3, 4, 5, 1, 2]`

- **Initial check**: If `nums[n-1] > nums[0]` (i.e., `2 > 3`), **no break** (0 breaks).
- **Iteration**:
    - `3 > 4`: **no break**
    - `4 > 5`: **no break**
    - `5 > 1`: **break** (1 break)
    - `1 > 2`: **no break**

The array has **1 break**, so it can be a valid rotated sorted array.

