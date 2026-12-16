---
Title: 'Python Dictionaries'
Description: 'Learn how to create, access, update, and remove key-value pairs in Python dictionaries.'
---

# Python Dictionaries

A dictionary in Python is a built-in data structure that stores information as **key-value pairs**. Each key is used to access its corresponding value.

## Creating a Dictionary

You can create a dictionary using curly braces (`{}`).

```python
student = {
    "name": "Alex",
    "age": 20,
    "course": "Python"
}
```

In this example:
- `"name"`, `"age"`, and `"course"` are keys.
- `"Alex"`, `20`, and `"Python"` are their corresponding values.

## Accessing Dictionary Values

Use a key inside square brackets to access its value.

```python
student = {"name": "Alex", "age": 20}

print(student["name"])
```

Output:

```text
Alex
```

You can also use the `get()` method.

```python
print(student.get("age"))
```

Output:

```text
20
```

## Adding and Updating Items

Assign a value to a new key to add an item. Assign a value to an existing key to update it.

```python
student = {"name": "Alex", "age": 20}

student["course"] = "Python"
student["age"] = 21

print(student)
```

Output:

```text
{'name': 'Alex', 'age': 21, 'course': 'Python'}
```

## Removing Items

Use the `pop()` method to remove an item by its key.

```python
student = {"name": "Alex", "age": 20}

student.pop("age")

print(student)
```

Output:

```text
{'name': 'Alex'}
```

## Checking Whether a Key Exists

Use the `in` keyword to check whether a key exists in a dictionary.

```python
student = {"name": "Alex", "age": 20}

print("name" in student)
print("grade" in student)
```

Output:

```text
True
False
```

## Conclusion

Python dictionaries make it easy to store and organize related information using key-value pairs. You can create dictionaries, access their values, add or update items, remove items, and check whether keys exist.

