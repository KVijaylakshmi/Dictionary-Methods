# Dictionary-Methods
Python has a set of built-in methods that you can use on dictionaries.
Method	Description
clear():	Removes all the elements from the dictionary
# dictionary with some initial values
d = {'apple': 2, 'banana': 3, 'orange': 1}

# performing some operations
d['apple'] = 5

d.clear()

print(d)
copy():	Returns a copy of the dictionary
original = {1: 'girl', 2: 'friend'}

# copying using copy() function
new = original.copy()

# removing all elements from the list
# Only new list becomes empty as copy()
# does shallow copy.
new.clear()

print('new: ', new)
print('original: ', original)
fromkeys():	Returns a dictionary with the specified keys and value
seq = ('a', 'b', 'c')
print(dict.fromkeys(seq, None))
get():	Returns the value of the specified key
d = {'Name': 'Ram', 'Age': '19', 'Country': 'India'}
print(d.get('Name'))
print(d.get('Gender'))
items():	Returns a list containing a tuple for each key value pair
d = {'Name': 'Ram', 'Age': '19', 'Country': 'India'}
print(list(d.items())[1][0])
print(list(d.items())[1][1])
keys():	Returns a list containing the dictionary's keys
d = {'Name': 'Ram', 'Age': '19', 'Country': 'India'}
print(list(d.keys()))
pop():	Removes the element with the specified key
d = {'Name': 'Ram', 'Age': '19', 'Country': 'India'}
d.pop('Age')
print(d)
popitem():	Removes the last inserted key-value pair
d = {'Name': 'Ram', 'Age': '19', 'Country': 'India'}
val = d.popitem()
print(val)

val = d.popitem()
print(val)
setdefault():	Returns the value of the specified key. If the key does not exist: insert the key, with the specified value
update()	:Updates the dictionary with the specified key-value pairs
d1 = {'Name': 'Ram', 'Age': '19', 'Country': 'India'}
d2 = {'Name': 'Neha', 'Age': '22'}

d1.update(d2)
print(d1)
values():	Returns a list of all the values in the dictionary
d = {'Name': 'Ram', 'Age': '19', 'Country': 'India'}
print(list(d.values()))
