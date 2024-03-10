# Array

Syntax: `{ value, value, ... }`

## Notes

An Array is a collection of values. When an Array is called, its values are evaluated before returning. For example, a stored expression of ``` `1d20` ``` will first "roll" before displaying its value.

Values within an array can be called and referenced individually through the value's index, starting at 0. For an array `ARRAY = { 0, 1, 2 }`, it's `0` value can be accessed by `ARRAY[0]`, it's `1` value by `ARRAY[1]`, and so on.

### Arrays and Operators

Arrays can be modified by addition, multiplication, etc. 

`{ 1, 5, 10 } + 5` would evaluate to `{ 6, 10, 15 }`