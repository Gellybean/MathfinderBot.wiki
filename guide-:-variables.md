# Variables

The main purpose of a character sheet is to store values and expressions so you can reference them later. These are your Variables.

This guide will use the creation of stats and expressions for a character to explain the use of variables, and why they might be useful. The examples will increase in complexity as it goes.

## Where to start?

You could create an entire set of vars that keep track of every possible stat your character sheet might contain, but why do that when all you want to do is create a few expressions that roll attacks and damage? Any complexity should be preferential to your purpose.



### __As an Example__

You could create a stat for your Strength modifier (`STRMOD = 3`), a Base Attack Bonus (`BAB = 1`), and then create an expression that adds those two values together to get your Attack bonus (``` ATKMOD = `STRMOD + BAB` ```). Finally you could create an Attack that adds 1d20 to the roll (``` ATK = `1d20 + ATKMOD` ```).

**OR**

Maybe that's too much. You could instead just create a value that stores your overall attack bonus (`ATKBON = 4`) and go from there (``` ATK =`1d20 + ATKBON` ```).

**OR**

Why use vars at all, when you could just /eval `1d20+4`?

A character sheet can contain many layers of evaluation, but more often than not, you just need to track a few numbers and add them to dice rolls. Keep it simple. Or don't...


## Going Deeper

*At this point, you're probably better off importing a character from a character-builder like Pathbuilder or PCGen. Or at the very least, using the built-in character sheet from using /char with the `New` action. If you're looking for something more complex than that—this is a good start.*

Setting your Strength modifier directly is fine for simplicity—it gets to the important number. However, you could calculate your Strength modifier using a STR_SCORE.

- `STR_SCORE = 17`
- ```STR = `mod(STR_SCORE)` ```

`mod()` is a special built-in function that can derive this modifier for you (integer math is weird). Check these out [here](https://github.com/Gellybean/MathfinderBot/wiki/eval-functions).

We now have a reasonable basis for calculating an attack bonus. `STR`, along with `BAB` (from the previous example) is good, but we're still lacking a way to track any other bonuses that can get applied to attacks, such as those that come from feats, weapon enchantments, debuffs, bards, etc. We can create a stat that can hold any additional modifiers.

`ATK_BONUS = 0` 

Now we can do something like ```ATK_STR =`STR + BAB + ATK_BONUS` ``` to get our attack bonus when using Strength-based weapons. 

This is pretty good for getting an accurate total. You may wish to account for Strength damage as well.

- `STR_DAMAGE = 0`
- ```ATK_STR = `STR + BAB + ATK_BONUS + mod(STR_DAMAGE)` ```

Okay. That's pretty dang accurate now.

### Bonuses

A value like `ATK_BONUS` is a good way to utilize bonuses. Let's say you get a +1 weapon.

- Add — `ATK_BONUS += $WEAPON:ENHANCEMENT:1`
- Remove — `ATK_BONUS -= $WEAPON`

This gives you a *+1 enhancement bonus* to your ATK_BONUS stat. You could instead set the ATK_BONUS manually each time you receive/lose a bonus or penalty, but this will help you track your bonuses accurately. When /eval'ing a lone stat, it will give you an output of all bonuses applied to it.

Bonuses help with tricky values specifically. For instance, calculating CMD. This is how it's worded:

> CMD = 10 + Base attack bonus + Strength modifier + Dexterity modifier + special size modifier + miscellaneous modifiers

with the added caveat:

> A creature can also add any circumstance, deflection, dodge, insight, luck, morale, profane, and sacred bonuses to AC to its CMD. Any penalties to a creature's AC also apply to its CMD. A flat-footed creature does not add its Dexterity bonus to its CMD.

This is not exactly trivial when dealing with all the bonuses.

Here is how a standard character sheet handles this evaluation:

```CMD = `10 + BAB + D_STR + D_DEX + CMD_BONUS + ((AC_BONUS $? CIRCUMSTANCE) + (AC_BONUS $? DEFLECTION) + (AC_BONUS $? DODGE) + (AC_BONUS $? INSIGHT) + (AC_BONUS $? LUCK) + (AC_BONUS $? MORALE) + (AC_BONUS $? PROFANE) + (AC_BONUS $? SACRED)) - SIZE_MOD` ```

This looks insane, but more importantly, it is accurate. Bonuses are useful for minimizing the amount of variables you need to represent a running total of one or many values added together.

## Into the Woods

*The previous examples are covered by the default (Pathfinder) character sheet. These concepts move beyond the standard supplementation, but will work well with them.*

### Arrays

You might attack multiple times in a single round; how do we streamline this? You could create an expression for every attack and call them one at a time. That's fine, but what if you want to simply full-attack one creature—wouldn't it be better to roll all your attacks at once?

You could use an Array, which are a collection of values. They are declared and assigned like so:

```MULTI_ATK = { `1d20 + ATK_STR`, `1d20 + ATK_STR` }```

Now, when you call `MULTI_ATK`, it will evaluate each expression and return the values separately.

Using a likely scenario, let's say you get some mid-combat bonuses to your attack: How do you apply this without adjusting your ATK_BONUS?

`MULTI_ATK + 2`

This adds 2 to each value inside of the array. As you can see, you don't need to modify variables every time you gain an (often fleeting) bonus to attack, damage, etc.

Let's build upon the previous example and make an iterative attack for our character. We will use the `&` prefix, which is shorthand for `1d20+`

``` F_ATK = { `&ATK_STR`, `&ATK_STR - 5`, `&ATK_STR - 10`  } ```

This rolls a single attack at your highest bonus, a second at a -5, a third at -10.

If you want to break up your attacks, you can access the individual expressions of an array by using index accessors:

`F_ATK[0]`

This represents the first member of the array, `&ATK_STR`. The second member would be accessed by `F_ATK[1]` and so on. 

 
  











