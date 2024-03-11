Syntax: `$NAME:TYPE:VALUE`

Usage:

> `NAME` [*required*] — Given name of bonus. This value can be any valid variable name. 

> *number* `TYPE` — The type of bonus. Accepts numbers corresponding to the bonus types listed below.

> *number* `VALUE` — Bonus amount.

# Notes

Bonuses allow you to create separately-tracked modifiers that you can apply and remove from Stat values. If you wanted to add a *+4 enhancement bonus* to your Charisma score, you could /eval `CHA_SCORE += $EAGLES:ENHANCEMENT:4`

The `NAME` portion of a bonus can be used to remove them from 1 or multiple stats at a time. For instance, you could remove a bonus named HASTE from a single stat by typing `AC_BONUS -= $HASTE` If you wanted to remove any bonus named "HASTE" from every stat on your character sheet, you could type `-$HASTE`

## Bonus Types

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