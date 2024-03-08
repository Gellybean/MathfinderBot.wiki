Usage:
/eval `expr`

> *string* `expr` — The given expression. (ex. `1+1` or `1d20`)


`/eval` is the core of MF-Bot. It evaluates any expression and returns a value, as well as any additional information such as dice roll summaries and errors.

![Screenshot 2024-03-06 095423](https://github.com/Gellybean/MathfinderBot/assets/10622391/ac70a115-5c96-41f0-9992-7b4de89b85e8)

# Operators

## Math ( `+` `-` `*` `/` )

It's in the name. Mathfinder allows you to perform basic mathematical operations using addition, subtraction, multiply, and divide. Keep in mind, numbers in MF-Bot are integers only, so any operations applied to them return whole numbers only.


## Dice ( `d` `h` `l` `r` )

Dice are for generating random numbers through simulated dice rolls. To "roll" two twenty-sided dice, the expression would be `2d20`. To roll two twenty-sided dice and keep the [h]ighest, you could do `2d20h1`. In order to keep the [l]owest, the expression would be `2d20l1` instead. As another example, if you wanted to roll 2d6 and [r]eroll any 1s that come up: `2d6r1`

## Assignment ( `=` )

> `STAT = 15` 

> ```EXPRESSION = `1d20 + STR_SCORE` ```

> `STRING = "Hello There"`

> `BONUS = $CATS_GRACE:ENHANCEMENT:4`

Variable assignment can be used for tracking numbers, storing expressions, and keeping general information.

> ### Stat 

When you assign a number [0-9] to a var, it becomes a stat. A stat is a special type of number which can store sub-values that represent bonuses to that stat.

> ### Expression

Expressions are stored evaluations. They are represented by an expression surrounded by backticks ``` ` ```, such as ``` `1d20 + 5` ``` 

> ### String

Strings are text values. You assign strings by encapsulating a message in double quotation marks `"`.  `"This is a string"`

**String Interpolation** — Strings have the added feature of dynamic substitution by encapsulating your expressions inside the string using `{ }` brackets. `"This string evaluates a stored {value}"`

There are more `data` types than the ones listed here. Check out this wiki's sidebar for more information.



 


