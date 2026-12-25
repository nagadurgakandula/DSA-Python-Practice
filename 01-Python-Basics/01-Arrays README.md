# ============================================
# 1. ACCESSING ELEMENTS
# ============================================

arr = [10, 20, 30, 40, 50]

print("Original Array:", arr)
print("First element (index 0):", arr[0])
print("Last element (index -1):", arr[-1])
print("Element at index 2:", arr[2])
print("Slicing [1:4]:", arr[1:4])

# Access using loop
print("All elements via index:")
for i in range(len(arr)):
    print(f"  arr[{i}] = {arr[i]}")


# ============================================
# 2. INSERTING ELEMENTS
# ============================================

arr = [10, 20, 30]

# Insert at end
arr.append(40)
print("After append(40):", arr)

# Insert at specific index
arr.insert(1, 15)
print("After insert(1, 15):", arr)

# Insert multiple elements
arr.extend([50, 60])
print("After extend([50, 60]):", arr)

# Insert at beginning
arr.insert(0, 5)
print("After insert(0, 5):", arr)


# ============================================
# 3. DELETING ELEMENTS
# ============================================

arr = [10, 20, 30, 40, 50]

# Delete by index
del arr[2]
print("After del arr[2]:", arr)

# Delete by value (first occurrence)
arr.remove(40)
print("After remove(40):", arr)

# Remove and return last element
last = arr.pop()
print("Popped element:", last)
print("After pop():", arr)

# Pop by index
val = arr.pop(0)
print("Popped index 0:", val)
print("After pop(0):", arr)

# Clear all
arr.clear()
print("After clear():", arr)


# ============================================
# 4. UPDATING ELEMENTS
# ============================================

arr = [10, 20, 30, 40, 50]

# Update single element
arr[2] = 35
print("After arr[2] = 35:", arr)

# Update multiple elements (slice)
arr[1:3] = [25, 35]
print("After slice update:", arr)

# Update by iterating
for i in range(len(arr)):
    arr[i] = arr[i] * 2

print("After multiplying each by 2:", arr)


# ============================================
# 5. SEARCHING
# ============================================

arr = [10, 20, 30, 40, 50]

# Using 'in' operator
print("Is 30 present?", 30 in arr)
print("Is 99 present?", 99 in arr)

# Using index() - finds first occurrence
try:
    print("Index of 40:", arr.index(40))
except ValueError:
    print("Not found")

# Linear search (manual)
def linear_search(arr, target):
    for i in range(len(arr)):
        if arr[i] == target:
            return i

    return -1


print("Linear search for 30:", linear_search(arr, 30))
print("Linear search for 99:", linear_search(arr, 99))


# ============================================
# 6. TRAVERSING USING FOR LOOPS
# ============================================

arr = [10, 20, 30, 40, 50]

# Method 1: Direct iteration
print("Method 1:")
for element in arr:
    print(element, end=" ")

print()

# Method 2: Using index
print("Method 2:")
for i in range(len(arr)):
    print(f"arr[{i}] = {arr[i]}")

# Method 3: Using enumerate
print("Method 3:")
for i, val in enumerate(arr):
    print(f"Index {i} -> {val}")

# Method 4: Reverse traversal
print("Method 4 (reverse):")
for i in range(len(arr) - 1, -1, -1):
    print(arr[i], end=" ")

print()


# ============================================
# 7. FINDING MAXIMUM AND MINIMUM
# ============================================

arr = [45, 12, 78, 3, 89, 23]

# Built-in functions
print("Max (built-in):", max(arr))
print("Min (built-in):", min(arr))

# Manual method
def find_max(arr):
    if not arr:
        return None

    max_val = arr[0]

    for x in arr:
        if x > max_val:
            max_val = x

    return max_val


def find_min(arr):
    if not arr:
        return None

    min_val = arr[0]

    for x in arr:
        if x < min_val:
            min_val = x

    return min_val


print("Max (manual):", find_max(arr))
print("Min (manual):", find_min(arr))


# ============================================
# 8. REVERSING AN ARRAY
# ============================================

arr = [1, 2, 3, 4, 5]

print("Original:", arr)

# Method 1: Using reverse() - in-place
arr1 = arr.copy()
arr1.reverse()

print("Using reverse():", arr1)

# Method 2: Using slicing
arr2 = arr[::-1]

print("Using slicing [::-1]:", arr2)

# Method 3: Using reversed() iterator
arr3 = list(reversed(arr))

print("Using reversed():", arr3)

# Method 4: Manual swap (two-pointer)
def reverse_array(arr):
    arr = arr.copy()

    left, right = 0, len(arr) - 1

    while left < right:
        arr[left], arr[right] = arr[right], arr[left]

        left += 1
        right -= 1

    return arr


print("Using two-pointer swap:", reverse_array(arr))

# outputs:

Original Array: [10, 20, 30, 40, 50]

First element (index 0): 10

Last element (index -1): 50

Element at index 2: 30

Slicing [1:4]: [20, 30, 40]

All elements via index:

arr[0] = 10

arr[1] = 20

arr[2] = 30

arr[3] = 40

arr[4] = 50

After append(40): [10, 20, 30, 40]

After insert(1, 15): [10, 15, 20, 30, 40]

After extend([50, 60]): [10, 15, 20, 30, 40, 50, 60]

After insert(0, 5): [5, 10, 15, 20, 30, 40, 50, 60]

After del arr[2]: [10, 20, 40, 50]

After remove(40): [10, 20, 50]

Popped element: 50

After pop(): [10, 20]

Popped index 0: 10

After pop(0): [20]

After clear(): []

After arr[2] = 35: [10, 20, 35, 40, 50]

After slice update: [10, 25, 35, 40, 50]

After multiplying each by 2: [20, 50, 70, 80, 100]

Is 30 present? True

Is 99 present? False

Index of 40: 3

Linear search for 30: 2

Linear search for 99: -1

Method 1:

10 20 30 40 50

Method 2:

arr[0] = 10

arr[1] = 20

arr[2] = 30

arr[3] = 40

arr[4] = 50

Method 3:

Index 0 → 10

Index 1 → 20

Index 2 → 30

Index 3 → 40

Index 4 → 50

Method 4 (reverse):

50 40 30 20 10

Max (built-in): 89

Min (built-in): 3

Max (manual): 89

Min (manual): 3

Original: [1, 2, 3, 4, 5]

Using reverse(): [5, 4, 3, 2, 1]

Using slicing [::-1]: [5, 4, 3, 2, 1]

Using reversed(): [5, 4, 3, 2, 1]

Using two-pointer swap: [5, 4, 3, 2, 1]
