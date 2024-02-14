# Evaluate

Usage:
/eval `expr`

*string* `expr` — The given expression. (ex. `1+1` or `1d20`)


`/eval` is the core of MF-Bot. It evaluates any expression and returns a value, as well as any additional information such as dice roll summaries and errors.

## Operators

### Basic Math ( `+` `-` `*` `/` )

MF-Bot allows for basic mathematical operations using addition, subtraction, multiply, and divide.


### Dice ( `d` `h` `l` `r` )

Dice expressions are an important part of any RPG expression engine. To roll two twenty-sided dice, the expression would be `2d20`. To roll two twenty-sided dice and keep the (h)ighest, you could do `2d20h1`. In order to keep the (l)owest, the expression would be `2d20l1` instead. As another example, if you wanted to roll 2d6 and (r)eroll any 1s that come up: `2d6r1`

### Assignment ( `=` )

Usage:
`VARIABLE_NAME `=` ASSIGNMENT`

Variable assignment is useful for tracking numbers and storing expressions (ex. `STR_SCORE = 15` or `ATK = "1d20 + STR_SCORE"`). You can assign new vars using one of two value types: numbers and strings. A `number` is simply a value 0-9. a `string` is a value enclosed in `"` as noted in the example. 

When you assign a number to a var, it becomes a stat. A `stat` is a special type of number which can store sub-values that represent bonuses to that stat.

When you assign a string to a var, it becomes an expression. An `expression` can be anything from a simple number to an expression that calls upon other expressions.

### Bonus ( `$` `+$` `-$` )

The Bonus operators allow you to modify the bonus values of any stat. A `bonus` is a sub-value of a stat that adds to the total. If you wanted to add a *+4 enhancement bonus* to your Charisma score, you could type `CHA_SCORE +$ EAGLES:ENHANCEMENT:4`. To remove this bonus: `CHA_SCORE -$ EAGLES`. To simply check your enhancement bonus to a stat, you could type `CHA_SCORE $ ENHANCEMENT`.

 


