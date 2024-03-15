Syntax: `{ value, value, ... }`

# Notes

An Array is a collection of values. When an Array is called, its values are evaluated before returning. For example, a stored expression of ``` `1d20` ``` will first "roll" before displaying its value.

### Index
Values within an array can be called and referenced individually through the value's index, starting at 0. 

For an array:

`ARRAY = { 0, 5, 10 }` 

### Indexes

It's first value (0) can be accessed by `ARRAY[0]`, it's second value (5) by `ARRAY[1]`, and so on.

### Operators

Arrays can be modified by addition, multiplication, etc. 

`{ 1, 5, 10 } + 5` = `[ 6, 10, 15 ]`

`{ 1, 5, 10 } * 5` = `[ 5, 25, 50 ]`

### Ranges

