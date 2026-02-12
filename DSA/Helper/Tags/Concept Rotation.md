### Left Rotation

**Definition**: In an array, left rotation shifts each element to the left by a specified number of positions. The first element moves to the end of the array.

**Example**:

- Array: `[1, 2, 3, 4, 5]`
    
- Rotate by 2 positions:
    
    - **Step 1**: `[2, 3, 4, 5, 1]` (after first rotation)
    - **Step 2**: `[3, 4, 5, 1, 2]` (final result)

### Right Rotation

**Definition**: In an array, right rotation shifts each element to the right by a specified number of positions. The last element moves to the front of the array.

**Example**:

- Array: `[1, 2, 3, 4, 5]`
    
- Rotate by 2 positions:
    
    - **Step 1**: `[5, 1, 2, 3, 4]` (after first rotation)
    - **Step 2**: `[4, 5, 1, 2, 3]` (final result)

### Summary

- **Left Rotation** by 2: `[1, 2, 3, 4, 5]` ➔ `[3, 4, 5, 1, 2]`
- **Right Rotation** by 2: `[1, 2, 3, 4, 5]` ➔ `[4, 5, 1, 2, 3]`