|Contents|
|:-------|
|<a href="#overview">Overview</a>|
|<a href='#plus'>(+) Operator</a>|
|<a href='#minus'>(-) Operator</a>
|<a href='#strchar'>String/Character Operators</a>|
|<a href='#compar'>Comparison Operators</a>|

# Overview

There are many operators in SQL, most of them are the same as other scripting/programming languages.

# Arithmetic Operators

## + Operator <a name=plus></a>
Performs addition on both sides of the operator.
### Example
```
SELECT (1 + 1) FROM DUAL;
```
Output:

| (1 + 1) |
|:--------|
| 2 |

## - Operator <a name=minus></a>
Performs subtraction on both sides of the operator.
### Example
```
SELECT (10 - 1) FROM DUAL;
```
Output:

| (10 - 1) |
|:---------|
| 9 |

# String/Character Operators  <a name=strchar></a>

## || Operator
Performs string concatenation on both sides of the operator. IIRC, both sides have to be strings, not sure though. :confused:
### Example
```
SELECT 'wow' || ' ' || 'such' || 'sql'
FROM DUAL;
```
Output:

<!--
motherfuckin html bitches

markdown doesn't like the vertical bars in tables
I SEE THIS!!!!
-->
<table>
    <tr>
        <th>'wow' || ' ' || 'such' || 'sql'</th>
    </tr>
    <tr>
        <td>wow suchsql</td>
    </tr>
</table>

# Comparison Operators <a name=compar></a>

## != Operator
Compares both sides of the operator and returns `TRUE` if they are not equal, `FALSE` if they are equal.

There are other inequality operators and they are: `<>`, and `^=`
### Example
```
SELECT (1 != 2), (69 <> 69)
FROM DUAL;
```
Outputs:

| (1 != 2) | (69 <> 69) |
|:---------|:-----------|
| TRUE | FALSE |

**_TODO: Add other operators._**