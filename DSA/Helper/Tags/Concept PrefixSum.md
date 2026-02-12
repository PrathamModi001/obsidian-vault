![[Pasted image 20240701210839.jpg]]
[[10. Longest Subarray with given Sum K(Positives)]]

# DRY RUN
Consider the input array `a = [3, 4, -7, 1, 3, 3, 1, -4]` and the target sum `k = 7`.

Here’s the initial state:

- `n = 8` (size of the array)
- `preSumMap = {}` (an empty map to store prefix sums)
- `sum = 0` (initial prefix sum)
- `maxLen = 0` (initial maximum length of subarray with sum `k`)

Now, let's iterate through the array and see the changes at each step:

### Iteration 1: `i = 0`, `a[i] = 3`

1. **Update Prefix Sum**: `sum = sum + a[i] = 0 + 3 = 3`
2. **Check if `sum` equals `k`**: `sum = 3` (not equal to `k = 7`)
3. **Calculate Remaining Sum**: `rem = sum - k = 3 - 7 = -4`
4. **Check if `rem` is in `preSumMap`**: `rem = -4` (not in `preSumMap`)
5. **Update `preSumMap`**: `preSumMap = {3: 0}` (store the current prefix sum with index)

### Iteration 2: `i = 1`, `a[i] = 4`

1. **Update Prefix Sum**: `sum = sum + a[i] = 3 + 4 = 7`
2. **Check if `sum` equals `k`**: `sum = 7` (equals `k = 7`)
3. **Update `maxLen**:` maxLen = max(maxLen, i + 1) = max(0, 1 + 1) = 2`
4. **Calculate Remaining Sum**: `rem = sum - k = 7 - 7 = 0`
5. **Check if `rem` is in `preSumMap`**: `rem = 0` (not in `preSumMap`)
6. **Update `preSumMap`**: `preSumMap = {3: 0, 7: 1}`

### Iteration 3: `i = 2`, `a[i] = -7`

1. **Update Prefix Sum**: `sum = sum + a[i] = 7 + (-7) = 0`
2. **Check if `sum` equals `k`**: `sum = 0` (not equal to `k = 7`)
3. **Calculate Remaining Sum**: `rem = sum - k = 0 - 7 = -7`
4. **Check if `rem` is in `preSumMap**:` rem = -7`(not in`preSumMap`)
5. **Update `preSumMap**:` preSumMap = {3: 0, 7: 1, 0: 2}`

### Iteration 4: `i = 3`, `a[i] = 1`

1. **Update Prefix Sum**: `sum = sum + a[i] = 0 + 1 = 1`
2. **Check if `sum` equals `k**:` sum = 1`(not equal to`k = 7`)
3. **Calculate Remaining Sum**: `rem = sum - k = 1 - 7 = -6`
4. **Check if `rem` is in `preSumMap**:` rem = -6`(not in`preSumMap`)
5. **Update `preSumMap**:` preSumMap = {3: 0, 7: 1, 0: 2, 1: 3}`

### Iteration 5: `i = 4`, `a[i] = 3`

1. **Update Prefix Sum**: `sum = sum + a[i] = 1 + 3 = 4`
2. **Check if `sum` equals `k**:` sum = 4`(not equal to`k = 7`)
3. **Calculate Remaining Sum**: `rem = sum - k = 4 - 7 = -3`
4. **Check if `rem` is in `preSumMap**:` rem = -3`(not in`preSumMap`)
5. **Update `preSumMap**:` preSumMap = {3: 0, 7: 1, 0: 2, 1: 3, 4: 4}`

### Iteration 6: `i = 5`, `a[i] = 3`

1. **Update Prefix Sum**: `sum = sum + a[i] = 4 + 3 = 7`
2. **Check if `sum` equals `k**:` sum = 7`(equals`k = 7`)
3. **Update `maxLen**:` maxLen = max(maxLen, i + 1) = max(2, 5 + 1) = 6`
4. **Calculate Remaining Sum**: `rem = sum - k = 7 - 7 = 0`
5. **Check if `rem` is in `preSumMap**:` rem = 0`(found in`preSumMap` at index 2)
6. **Calculate Length**: `len = i - preSumMap[rem] = 5 - 2 = 3`
7. **Update `maxLen**:` maxLen = max(maxLen, len) = max(6, 3) = 6`
8. **Update `preSumMap**:` preSumMap = {3: 0, 7: 1, 0: 2, 1: 3, 4: 4}`

### Iteration 7: `i = 6`, `a[i] = 1`

1. **Update Prefix Sum**: `sum = sum + a[i] = 7 + 1 = 8`
2. **Check if `sum` equals `k**:` sum = 8`(not equal to`k = 7`)
3. **Calculate Remaining Sum**: `rem = sum - k = 8 - 7 = 1`
4. **Check if `rem` is in `preSumMap**:` rem = 1`(found in`preSumMap` at index 3)
5. **Calculate Length**: `len = i - preSumMap[rem] = 6 - 3 = 3`
6. **Update `maxLen**:` maxLen = max(maxLen, len) = max(6, 3) = 6`
7. **Update `preSumMap**:` preSumMap = {3: 0, 7: 1, 0: 2, 1: 3, 4: 4, 8: 6}`

### Iteration 8: `i = 7`, `a[i] = -4`

1. **Update Prefix Sum**: `sum = sum + a[i] = 8 + (-4) = 4`
2. **Check if `sum` equals `k**:` sum = 4`(not equal to`k = 7`)
3. **Calculate Remaining Sum**: `rem = sum - k = 4 - 7 = -3`
4. **Check if `rem` is in `preSumMap**:` rem = -3`(not in`preSumMap`)
5. **Update `preSumMap**:` preSumMap = {3: 0, 7: 1, 0: 2, 1: 3, 4: 4, 8: 6}`

After the loop completes, the longest subarray with a sum of `k = 7` has a length of `maxLen = 6`. This subarray is `[3, 4, -7, 1, 3, 3]`.