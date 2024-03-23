# Order of Operations

Just like a calculator, certain operators take precedent over others when being evaluated. Multiplication happens before addition, division before subtraction, etc. The following table lists operation priority from highest to lowest.

| Name        | Character | Interaction | Description                                 | Example                         |
| :---        | :---:     | :---:       | :---                                        | :---
| Not         | !         | Unary       | Returns the opposite of a true/false value  | `!(value > 10)`
| Base        | @         | Unary       | Gets base value of a Stat                   | `RANKS = @SKL_ACR`
| Remove      | \         | Unary       | Deletes the attached variable               | `\VARIABLE`
| Roll        | &         | Unary       | Shorthand for `1d20+`                       | `&5` `&ATK_BONUS`
| ToStr       | %         | Unary       | Returns string version of value             | `"The value is " + %5`
| Multiply    | *         | Binary      | Multiplies two values                       | `4 * 4`
| Divide      | /         | Binary      | Divides two values                          | `5 / 5`
| Modulo      | %         | Binary      | Gets the modulus of two values              | `6 % 6`
| Add         | +         | Binary      | Adds to values                              | `7 + 7`
| Subtract    | -         | Binary      | Subtracts two values                        | `8 - 8`
| Append      | >>>       | Binary      | Append values to a collection               | `{1, 2, 3} >>> 4`
| Push        | <<        | Binary      | Change values in a collection               | `{0,0,0} << 1d20`
| Pull        | >>        | Binary      | Get specified values from collection        | `{1, 2, 3} >> 3`
| Greater...  | >         | Binary      | Returns true if left is greater             |
| ...or Equal | >=        | Binary      | Returns true if left is greater or equal    |
| Lesser...   | <         | Binary      | Returns true if left is lesser              |
| ...or Equal | <=        | Binary      | Returns true if left is lesser or equal     |
| Equals      | ==        | Binary      | Returns true if both values are equal       |
| Not Equals  | !=        | Binary      | Returns true if both values are not equal   |
| Get Bonus   | $?        | Binary      | Gets specified bonus type value from stat   | `STAT $? ENHANCEMENT`
| Or          | \|\|      | Binary      | Returns true if either values are true      | `VALUE < 5 \|\| IS_EPIC` 
| And         | &&        | Binary      | Returns true if both values are true        | 
| Ternary     | ? :       | Ternary     | Returns left if true, right if false        | `1 > 0 ? TRUE : FALSE`
| Assignment  | =, +=, ...| Binary      | Assigns values to variables                 |
| Pipe        | \|        | Terminator  | Returns value to following expression       | 
| Semicolon   | ;         | Terminator  | Ends an expression                          |
