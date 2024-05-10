Syntax: `{ value, value, ... }`

# Notes

An Array is a collection of values. When an Array is called, its values are evaluated before returning. For example, a stored expression of ``` `1d20` ``` will first "roll" before displaying its value.

## Members

> LEN

Returns array length.

> IDX

Shorthand for LEN - 1.

> KEY(index)

Returns index key (or `%` if none).

## Indexes
Values within an array can be called and referenced individually through the value's index, starting at 0. 

For the array: `ARRAY = { 0, 5, 10 }` It's first value `0` can be accessed by `ARRAY[0]`, it's second value `5` by `ARRAY[1]`, and so on.

### Ranges and Ordering

You can access a range of indexes using a Range value: `ARRAY[0..3]` This will get you indexes 0 through 3 of a given array. You can also reverse the ranges to go *backwards* through an array, thus returning the values in reverse...

- `ARRAY[3..0]` This goes from index 3 to index 0, creating a new array of values in that order. 

You can also use negative numbers in arrays, such as: `ARRAY[-1]` This indicates `ARRAY LENGTH - 1`. This is useful because it lets you start from the final index of an array, which might be otherwise unknown. 

- `ARRAY[-1..0]` This will return a reversed-order array.

### Special Indexes

> ### [.^]  

- Returns a single random element from an array

> ### [^^]

- Returns length of array

## Operator Interactions

Arrays can be modified by addition, multiplication, equality operators, etc. 

- `{ 1, 5, 10 } + 5` = `[ 6, 10, 15 ]`
- `{ 1, 5, 10 } * 5` = `[ 5, 25, 50 ]`

> ###

- `{ 1, 5, 10 } > 5` = `[True, False, False]`
- `{ 1, 5, 10 } > 5 ? "HIT":"MISS"` = `[HIT, MISS, MISS]`

### Initialization

- `{} + 5` = `[ 0, 0, 0, 0, 0 ]`

Adding a number to an empty array initializes the count. By default, all values are set to 0.

> ### Push (`<<`)

You can assign values to an array using the Push operator:

- `{ 1, 5, 10 } << 5` = `[ 5, 5, 5 ]`
- `{} + 5 << 5` = `[ 5, 5, 5, 5, 5 ]`

Pushing single values can be useful for generating a group of dice rolls. For instance, `{} + 3 << 1d20` will create an array of 3 randomly generated numbers. However, When paired with a special predicate function, the `<<` operator can assign values more dynamically:

- `{ 1, 5, 10, 15 } << -> { _ == 5 ? "FIVE" : _ }` = `[ 1, FIVE, 10, 15 ]`
- `{} + 5 << -> { i }` = `[ 0, 1, 2, 3, 4 ]`

> ### Pull (`>>`)

You can filter specific values from an array using the Pull operator. Much like Push, can use a single value or function to determine which values are returned.

- `{ 1, 5, 10 } >> 10` = `[ 10 ]`
- `{ 1, 5, 10 } >> -> { _ > 4 }` = `[ 5, 10 ]`

### _ and i

A couple examples above use a function call to determine each value in an array. Variables that represent the current value `_` (if any) and iterator `i` are included in these calls for convenience. 

You can provide your own function to any operator that accepts one. Pushes and Pulls both require a function that takes 2 parameters, replacing `_` and `i` respectively.


> ### Append (`>>>`)

Append lets you add value to the end or beginning of an array sequence.

- `{ 1, 5, 10 } >>> 5` = `[ 1, 5, 10, 5 ]`
- `5 >>> { 1, 5, 10 }` = `[ 5, 1, 5, 10 ]`
- `{ 1, 5, 10 } >>> { 1, 2, 3 }` = `[ 1, 5, 10, 1, 2, 3 ]`

> ### Self (`#`)

When used in a ternary statement, the `#` symbol can be used to return an existing value from an array, which is useful when you only want *some* values in an array to change:

- `{ 1, 5, 10 } <= 5 ? "MISS" : #` = `[ MISS, MISS, 10 ]`




