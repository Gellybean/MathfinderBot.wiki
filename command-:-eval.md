Usage:
/eval `expr`

> *string* `expr` — The given expression. (ex. `1+1` or `1d20`)

![Screenshot 2024-03-17 193023](https://github.com/Gellybean/MathfinderBot/assets/10622391/5aba3800-08dd-4dc3-adda-fbdbf9ad5963)

`/eval` is the core of MF-Bot. It evaluates any expression and returns a value, as well as any additional information such as dice roll summaries and errors.

# Operators

## Math ( `+` `-` `*` `/` )

It's in the name. Mathfinder allows you to perform basic mathematical operations using addition, subtraction, multiply, and divide. Keep in mind, numbers in MF-Bot are integers only, so any operations applied to them return whole numbers only.

For more advanced operations, there are many more operators, which are discussed more in-depth [here](https://github.com/Gellybean/MathfinderBot/wiki/guide-:-operators).


## Dice ( `d` `h` `l` `r` )

Dice are for generating random numbers through simulated dice rolls. To "roll" two twenty-sided dice, the expression would be `2d20`. To roll two twenty-sided dice and keep the [h]ighest, you could do `2d20h1`. In order to keep the [l]owest, the expression would be `2d20l1` instead. If you wanted to roll 2d6 and [r]eroll any 1s that come up: `2d6r1`

## Assignment ( `=` )

> `STAT = 15` 

> ```EXPRESSION = `1d20 + STR_SCORE` ```

> `STRING = "Hello There"`

Variable assignment can be used for tracking numbers, storing expressions, and keeping general information.

> ### Stat 

When you assign a number [0-9] to a var, it becomes a stat. A stat is a special type of number which can store sub-values that represent bonuses to that stat.

> ### Expression

Expressions are stored evaluations. They are represented by an expression surrounded by backticks ``` ` ```, such as ``` `1d20 + 5` ``` 

> ### String

Strings are text values. You assign strings by encapsulating a message in double quotation marks `"`.  `"This is a string"`

**String Interpolation** — Strings have the added feature of dynamic substitution by encapsulating your expressions inside the string using `{ }` brackets. `"This string evaluates a stored {value}"`

There are more data types than the ones listed here. Check out the `data` entries in this wiki for more information.

 


