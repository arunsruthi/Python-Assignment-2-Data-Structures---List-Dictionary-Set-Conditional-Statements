**LINK: https://colab.research.google.com/drive/1XWil-ZkajkPmNFf90etkEehxDnI-kZs3**
# Python-Assignment-2-Data-Structures---List-Dictionary-Set-Conditional-Statements<br>
#**List**<br>
Lists are used to store multiple items in a single variable.<br>

Lists are one of 4 built-in data types in Python used to store collections of data, the other 3 are Tuple, Set, and Dictionary, all with different qualities and usage.<br>

Lists are created using square brackets:<br>

Create a List:<br>

thislist = ["apple", "banana", "cherry"]<br>
print(thislist)<br>
**Python - List Methods**<br>
**Method**	      **Description**<br>
append()-	Adds an element at the end of the list<br>
clear()-	Removes all the elements from the list<br>
copy()-	Returns a copy of the list<br>
count()-Returns the number of elements with the specified value<br>
extend()-	Add the elements of a list (or any iterable), to the end of the current list<br>
index()-	Returns the index of the first element with the specified value<br>
insert()-	Adds an element at the specified position<br>
pop()	-Removes the element at the specified position<br>
remove()-Removes the item with the specified value<br>
**Python Dictionaries**<br>
Dictionaries are used to store data values in key:value pairs.<br>
A dictionary is a collection which is ordered*, changeable and do not allow duplicates.<br>
Dictionaries are written with curly brackets, and have keys and values:<br>
Create and print a dictionary:<br>

thisdict = {<br>
  "brand": "Ford",<br>
  "model": "Mustang",<br>
  "year": 1964<br>
}<br>
print(thisdict)<br>
**Set**<br>
Sets are used to store multiple items in a single variable.<br>

Set is one of 4 built-in data types in Python used to store collections of data, the other 3 are List, Tuple, and Dictionary, all with different qualities and usage.<br>

A set is a collection which is unordered, unchangeable*, and unindexed.<br>
reverse()	Reverses the order of the list<br>
sort()	Sorts the list<br>
# Conditional Statements in Python<br>

Conditional statements allow a Python program to execute different blocks of code depending on whether a condition evaluates to `True` or `False`. Unlike languages that use curly braces `{}`, Python uses **indentation** (standardly 4 spaces) to define code blocks.<br>

---

## 1. `if`, `elif`, and `else`<br>

Use `if` to test an initial condition, `elif` (else if) to test additional conditions sequentially, and `else` as a fallback when none of the preceding conditions are `True`.<br>

### Syntax<br>
```python<br>
if condition_1:<br>
    # runs if condition_1 is True<br>
elif condition_2:<br>
    # runs if condition_1 is False and condition_2 is True<br>
else:<br>
    # runs if all conditions above are False<br>





