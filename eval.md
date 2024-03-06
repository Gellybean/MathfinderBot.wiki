Usage:
/eval `expr`

> *string* `expr` — The given expression. (ex. `1+1` or `1d20`)


`/eval` is the core of MF-Bot. It evaluates any expression and returns a value, as well as any additional information such as dice roll summaries and errors.

![Screenshot 2024-03-06 095423](https://github.com/Gellybean/MathfinderBot/assets/10622391/ac70a115-5c96-41f0-9992-7b4de89b85e8)

# Operators

## Math ( `+` `-` `*` `/` )

It's in the name. Mathfinder allows you to perform basic mathematical operations using addition, subtraction, multiply, and divide. Keep in mind, numbers in MF-Bot are integers only, so any operations applied to them return whole numbers only.


## Dice ( `d` `h` `l` `r` )

Dice are for generating random numbers through simulated dice rolls. To "roll" two twenty-sided dice, the expression would be `2d20`. To roll two twenty-sided dice and keep the (h)ighest, you could do `2d20h1`. In order to keep the (l)owest, the expression would be `2d20l1` instead. As another example, if you wanted to roll 2d6 and (r)eroll any 1s that come up: `2d6r1`

## Assignment ( `=` )

> `STAT = 15` 

> ```EXPRESSION = `1d20 + STR_SCORE` ```

> `STRING = "Hello There"`

> `BONUS = $CATS_GRACE:ENHANCEMENT:4`

Variable assignment can be used for tracking numbers, storing expressions, and keeping general information. These data types are as follows: 

> ### Stat 

When you assign a number [0-9] to a var, it becomes a stat. A stat is a special type of number which can store sub-values that represent bonuses to that stat.

> ### Expression

Expressions are stored evaluations. They are represented by an expression surrounded by backticks ``` ` ```, such as ``` `1d20 + 5` ``` 

> ### String

Strings are text values. You assign strings by encapsulating a message in double quotation marks `"`.  `"This is a string"`

**String Interpolation** — Strings have the added feature of dynamic substitution by encapsulating your expressions inside the string using `{ }` brackets. `"This string evaluates a stored {value}"`
   
> ### Bonus

Syntax: `$NAME:TYPE:VALUE`

> `NAME` [*required*] — Given name of bonus. This value can be any valid variable name. 

> *number* `TYPE` — The type of bonus. Accepts numbers corresponding to the bonus types listed below.

> *number* `VALUE` — Bonus amount.

Bonuses allow you to create separately-tracked modifiers that you can apply and remove from Stat values. If you wanted to add a *+4 enhancement bonus* to your Charisma score, you could type `CHA_SCORE += $EAGLES:ENHANCEMENT:4`

The `NAME` portion of a bonus can be used to remove them from 1 or multiple stats at a time. For instance, you could remove a bonus named HASTE from a single stat by typing `AC_BONUS -= $HASTE` If you wanted to remove it from all stats, you could type `-$HASTE`

Bonus types can be called by their name or associated number. They are as follows:

<sub>EMPTY = -1</sub>            
<sub>TYPELESS = 0</sub>            
<sub>ALCHEMICAL = 1</sub>            
<sub>ARMOR = 2</sub>            
<sub>CIRCUMSTANCE = 3</sub>            
<sub>COMPETENCE = 4</sub>           
<sub>DEFLECTION = 5</sub>            
<sub>DODGE = 6</sub>          
<sub>ENHANCEMENT = 7</sub>           
<sub>INHERENT = 8</sub>            
<sub>INSIGHT = 9</sub>            
<sub>LUCK = 10</sub>            
<sub>MORALE = 11</sub>            
<sub>NATURAL = 12</sub>            
<sub>PROFANE = 13</sub>           
<sub>RACIAL = 14</sub>            
<sub>RESISTANCE = 15</sub>           
<sub>SACRED = 16</sub>            
<sub>SHIELD = 17</sub>            
<sub>SIZE = 18</sub>           
<sub>TRAIT = 19</sub>        
<sub>PENALTY = 20</sub>           
<sub>OVERRIDE = 21</sub>

**Note** — The OVERRIDE bonus-type changes the *entire* value of a stat while applied. While rare in a game of Pathfinder, this can be useful for anything that sets a particular value to a specific number, such as Feeblemind. Only 1 of these bonuses can be active on a given stat at any time. 



 


