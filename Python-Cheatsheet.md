## Cheatsheets and resources

1. [Python'2.7'Quick'Reference'Sheet](http://sleet.aos.wisc.edu/~gpetty/wp/wp-content/uploads/2011/10/Python_qr.pdf), and
2. [Dave Child's Python cheatsheet](http://www.cheatography.com/davechild/cheat-sheets/python/)

Also check out our list of resources [here](https://github.com/rochelleterman/PS239T/blob/master/C_resources.md)

## 1. Types and common operators / functions

* `a in b`: Test whether `a` is contained in `b`. `b` can be a string, list, tuple, set or dictionary.

* `a not in b`: Returns true ir `a` is NOT contained in `b`. `b` can be a string, list, tuple, set or dictionary.

* `type(obj)`: Returns the data type of an `obj`.

* `str(obj)`: Returns a string representation of an `obj`, i.e. `obj` coerced to a string

* `int(obj)`: Returns an integer representation of an `obj`,  i.e. `obj` coerced to an integer

* `int(obj)`: Returns a float representation of an `obj`,  i.e. `obj` coerced to an float

* `len(seq)`: Returns the number of items in a sequence `seq`: a sequence can be a string, list, tuple, etc.

* 1range(int)1: Returns a sequences of integers from 0 to `int`-1.

* `range(start, end, by)`: Returns a sequences of integers from `start` to `end`-1, in steps of `by`.

```python
> range(4, 10, 2)
4, 6, 8
```

## 2. Strings

* `string[index1 : index2]`: Slices a `string` from `index1` to `index2` (excluding index2)

* `string.upper()`: Makes a `string` all uppercase.

```python
> s = "donut"
> s.upper()
DONUT
```

* `string.lowercase()`: Makes a `string` all lowercase.

* `string.join(list)`: Concatenates each item in `list` with the delimiter `string`.

```python
> l = ["Billy", "Bob", "Thorton"]
> "".upper(l)
"BillyBobThorton"
> "--".upper(l)
"Billy--Bob--Thordon"
```

* `string1.startswith(string2)`: Returns `True` if `string1` starts with `string2`. 

* `string1.endswith(string2)`: Returns `True` if `string1` ends with `string2`. 

## 3. Lists

* `list[index]`: Finds the item in `list` with the position `index`.

* `list[index1 : index2]`: Slices a `list` from `index1` to `index2` (excluding index2)

* `list.append(obj)`: Appends `obj` to the end of `list`

* `list.extend(obj)`: Extends `list` to include `obj`, which is usually another list.

* `list.index(obj)`: Returns index of first occurrence of `obj` in `list`; raises `ValueError` if `obj` not in `list.`

* `list.remove(obj)`: Removes first instance of `obj` in `list`; raises `ValueError` if `obj` not in `list.`

* `list.sort()`: Sorts `list` in order, in place.

## 4. Dictionaries

## 5. Conditionals

## 6. Functions

## 7. Loops