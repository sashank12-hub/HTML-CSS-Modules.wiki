Rules for naming variables.
- Names can contain letters, digits, underscores, and dollar signs.
- Names must begin with a letter.
- Names can also begin with $ and _.
- Names are case sensitive (y and Y are different variables).
- Reserved words (like JavaScript keywords) cannot be used as names.
Casing:
- Camel Case: totalSum (We use camel case for JS)
- Pascal Case: TotalSum
- Snake Case: total_sum

Operator are symbols used to perform some actions on variables. JavaScript
supports many operators like:
● Arithmetic Operators
● Assignment Operators
● Comparison Operators: <, >, <=, >=, ==, ===, !=
● Conditional Operator: &&, || Ternary Operator ?=
● Logical Operators
● Type Operators: typeof and instanceof;

Primitive data types:
● number - 90, 90.99
● string - “Apple”, “a”, ‘Apple’, ‘a’
● boolean - true or false
● null
● undefined
● Symbol
Reference type
● Objects
● Arrays
Both integers and decimal numbers are of type Number.
JavaScript Numbers are always 64-bit Floating Point where the number is stored
in 52 bits (0 - 51), the exponent is stored in next 11 bits (52 - 62) and the last 1 bit
(63) is for sign.
For example,
var num1 = 10;
var num2 = 10.3;

Note: Infinity and NaN are also of type numbers. You can check it by isFinite(val)
and isNan(val);
We can convert our numbers to strings and strings numerals to numbers.
● variable.toString()
● parseInt(val)
● parseFloat(val)
We can also round-off these numbers
● variable.toFixed()
● variable.toFixed(2)


