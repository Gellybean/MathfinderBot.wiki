*With the assumption that you want to utilize some value tracking without creating a standard (Pathfinder) character sheet, this guide should help you out.*

# Starting from Scratch

The main purpose of a character sheet is to store values and expressions so you can reference them later. These are your Variables.

You could create an entire set of vars that keep track of every possible stat your character sheet might contain, but why do that when all you want to do is create a few expressions that roll attacks and damage? Any complexity should be preferential to your purpose.

### As an Example

You could create a stat for your Strength modifier (`STRMOD = 3`), a Base Attack Bonus (`BAB = 1`), and then create an expression that adds those two values together to get your Attack bonus (``` ATKBON = `STRMOD + BAB` ```). Finally you could create an Attack that adds 1d20 to the roll (``` ATK = `1d20 + ATKBON` ```).

**OR**

Maybe that's too much. You could instead just create a value that stores your overall attack bonus (`ATKBON = 4`) and go from there (``` ATK =`1d20 + ATKBON` ```).

**OR**

Why use vars at all, when you could just /eval `1d20+4`?

A sufficiently-complex character sheet can contain many layers of evaluation, but more often than not, you just need to track a few numbers and add them to dice rolls. Keep it simple. 






