Syntax: `{ value, value, ... }`

# Notes

An Array is a collection of values. When an Array is called, its values are evaluated before returning. For example, a stored expression of ``` `1d20` ``` will first "roll" before displaying its value.

## Index
Values within an array can be called and referenced individually through the value's index, starting at 0. 

For an array:

`ARRAY = { 0, 5, 10 }` 

## Indexes

It's first value (0) can be accessed by `ARRAY[0]`, it's second value (5) by `ARRAY[1]`, and so on.

### Ranges

You can access a range of indexes using a Range value: `ARRAY[0..3]` This will get you indexes 0 through 3 of a given array. You can also reverse the ranges to go *backwards* through an array, thus returning the values in reverse...

- `ARRAY[3..0]` This goes from index 3 to index 0, creating a new array of values in that order. 

You can also use negative numbers in arrays, such as: `ARRAY[-1]` This indicates `ARRAY LENGTH - 1`. This is useful because it lets you start from the final index of an array, which might be otherwise unknown. 

- `ARRAY[-1..0]` This will return a reversed-order array.

## Operator Interactions

Arrays can be modified by addition, multiplication, equality operators, etc. 

- `{ 1, 5, 10 } + 5` = `[ 6, 10, 15 ]`
- `{ 1, 5, 10 } * 5` = `[ 5, 25, 50 ]`

###

- `{ 1, 5, 10 } > 5` = `[True. False, False]`
- `{ 1, 5, 10 } > 5 ? "HIT":"MISS"` = `[HIT, MISS, MISS]`

### > Self (`#`)

The `#` symbol returns the existing value, which is useful when you only want *some* values in an array to change...

- `{ 1, 5, 10 } <= 5 ? "MISS" : #` = `[ MISS, MISS, 10 ]`

### > 


