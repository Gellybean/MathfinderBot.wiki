# Evaluate

Usage:
/eval `expr`

*string* `expr` — The given expression. (ex. `1+1` or `1d20`)


`/eval` is the core of MF-Bot. It evaluates any expression and returns a value, as well as any additional information such as dice roll summaries and errors.

## Operators

### Basic Math ( `+` `-` `*` `/` )

MF-Bot allows for basic mathematical operations using addition, subtraction, multiply, and divide.


### Dice ( `d` `h` `l` `r` )

Generating random numbers through simulated dice rolls. To "roll" two twenty-sided dice, the expression would be `2d20`. To roll two twenty-sided dice and keep the (h)ighest, you could do `2d20h1`. In order to keep the (l)owest, the expression would be `2d20l1` instead. As another example, if you wanted to roll 2d6 and (r)eroll any 1s that come up: `2d6r1`

### Assignment ( `=` )

**Example**

> ````VALUE = 15```` 

> ```EXPRESSION = `1d20 + STR_SCORE` ```

> ```STRING = "Hello There"```

Variable assignment can be used for tracking numbers, storing expressions, and keeping general information. These data types are as follows: 

`Stat` 

When you assign a number [0-9] to a var, it becomes a stat. A `stat` is a special type of number which can store sub-values that represent bonuses to that stat.

`String`

You assign strings by encapsulating a message in double quotation marks `"` Strings are text values with the added feature of expression evaluation by encapsulating your expressions inside `{ }` brackets. Ex. `"This string evaluates a {value}"`

`Expression`

Expressions are simply stored evaluations, such as `1+1` or `1d20 + 5`. They are assigned using the backtick ``` ` ```, such as ``` EXPR = `1d20 + 5` ```    



### Bonus ( `$` `+$` `-$` )

**Usage**

`$?` — `STAT_VALUE $ BONUS_TYPE`

`+$` — `STAT_VALUE +$ NAME:BONUS_TYPE:NUMBER`

`-$` — `STAT_VALUE -$ NAME`

The Bonus operators allow you to modify the bonus values of any stat. A `bonus` is a sub-value of a stat that adds to the total. If you wanted to add a *+4 enhancement bonus* to your Charisma score, you could type `CHA_SCORE +$ EAGLES:ENHANCEMENT:4`. To remove this bonus: `CHA_SCORE -$ EAGLES`. To simply check your enhancement bonus to a stat, you could type `CHA_SCORE $ ENHANCEMENT`.

Names applied to bonuses are arbitrary; Bonus-types are not. However, you can use their associated number instead of the full bonus-type. 

TYPELESS = 0            
ALCHEMICAL = 1            
ARMOR = 2            
CIRCUMSTANCE = 3            
COMPETENCE = 4           
DEFLECTION = 5            
DODGE = 6          
ENHANCEMENT = 7           
INHERENT = 8            
INSIGHT = 9            
LUCK = 10            
MORALE = 11            
NATURAL = 12            
PROFANE = 13           
RACIAL = 14            
RESISTANCE = 15           
SACRED = 16            
SHIELD = 17            
SIZE = 18           
TRAIT = 19        
PENALTY = 20           
BASE = 21

The `BASE` bonus-type is a special type that overrides *all* values related to a given stat. While rare in a game of Pathfinder, this can be useful for anything that sets a particular value to a specific number, such as Feeblemind.

 


