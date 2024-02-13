# Evaluate

Usage:
/eval `expr`

*string* `expr` — The given expression. (ex. `1+1` or `1d20`)


`/eval` is the core of MF-Bot. It evaluates any expression and returns a value, as well as any additional information such as dice roll summaries and errors.

## Operators

### `+` `-` `*` `/`

MF-Bot allows for basic mathematical operations using addition, subtraction, multiply, and divide.


### `d` `h` `l` `r`

Dice expressions are an important part of any RPG expression engine. To roll two twenty-sided dice, the expression would be `2d20`. To roll two twenty-sided dice and keep the (h)ighest, you could do `2d20h1`. In order to keep the (l)owest, you would do `2d20l1` instead. Say you wanted to roll 2d6 and (r)eroll any 1s that come up: `2d6r1`

### `=`

Variable assignment is a key feature (ex. `STR_SCORE = 15` or `ATK = "1d20 + STR_SCORE"`). You can assign new vars using one of two value types: numbers and strings. A `number` is simply a value 0-9. a `string` is a value enclosed in `"` as noted in the example. 

When you assign a number to a var, it becomes a special value type known as a stat. A `stat` is a special type of number which can store sub-values that represent bonuses to that stat.

When you assign a string to a var, it becomes an expression. An `expression` can be anything from a simple number to an expression that calls upon other expressions. 

 


