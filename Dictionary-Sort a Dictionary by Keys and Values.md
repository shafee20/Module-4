# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
```
my_dict = {'b': 'banana', 'a': 'apple', 'd': 'orange', 'c': 'grapes'}

# Sort by keys
sort_keys = dict(sorted(my_dict.items()))

# Sort by values
sort_values = dict(sorted(my_dict.items(), key=lambda item: item[1]))

print("Original Dictionary:", my_dict)
print("Sorted by Keys:", sort_keys)
print("Sorted by Values:", sort_values)
```

## Sample Output
```
Original Dictionary: {'b': 'banana', 'a': 'apple', 'd': 'orange', 'c': 'grapes'}

Sorted by Keys: {'a': 'apple', 'b': 'banana', 'c': 'grapes', 'd': 'orange'}

Sorted by Values: {'a': 'apple', 'b': 'banana', 'c': 'grapes', 'd': 'orange'}
```

## Result
Thus, the Python program to sort a dictionary alphabetically by keys and values using the sorted() function was executed successfully.
