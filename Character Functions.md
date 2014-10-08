<a href='#lower'>| Lower |</a>
<a href='#upper'>| Upper | </a>
<a href='#initcap'>| InitCap |</a>
<a href='#trim'>| Trim |</a>
<a href='#trim'>| Substr |</a>
<a href='#concat'>| Concat | </a>
<a href='#replace'>| Replace| </a>
<a href='#soundex'>| Soundex | </a>
<a href='#length'>| Length | </a>

<a name=lower></a>

## LOWER(string1) <a name=lower></a>

*Converts string1 to lower case
### Examples 

```
-- When Comparing values, must use lower in the WHERE 
SELECT *
FROM Student.myTable
WHERE LOWER(inputValue) = DBvalue
```

------------------------------------------------------------------------------------------------------------------------------------------------------------------
## UPPER(string1) <a name=upper></a>
*Converts string1 to Upper Case
### Examples ===
```
-- Assume for this example that Lawrence and Wichita exist
SELECT UPPER(CITY)
from Student.Zipcode;	
```
Output:

| UPPER(CITY) |
|:------------|
| LAWRENCE |
| WICHITA |

------------------------------------------------------------------------------------------------------------------------------------------------------------------
## INITCAP(string1) 
*Capitalizes first letter of string1
### Examples 
```
-- Assume for this example that lawrence and wichita exist
SELECT INITCAP(CITY)
from Student.Zipcode;	
```
Output:
| UPPER(CITY) |
| Lawrence |
| Wichita |

------------------------------------------------------------------------------------------------------------------------------------------------------------------
## TRIM([LEADING|TRAILING|BOTH] trim_character FROM string1)  <a name=trim></a>
* Trims **ALL** leading / trailing / both sides of a string of character(s)
### Examples 
//Trim leading zeroes from 006610://
```
SELECT TRIM(LEADING '0' FROM Zip) as zip
FROM Student.Zipcode;
-- 
```
Output:
| Zip |
| 6610 |

//Trim Trailing zeroes from 066100://
```
SELECT TRIM(TRAILING '0' FROM '066100') as Zip
FROM Dual;
```
Output:
| Zip |
| 0661 |

//Trim Both Leading, and Trailing 0's from 066100//
```
SELECT TRIM(BOTH '0' FROM '066100') as Zip
FROM Dual;
```
Output:
| Zip |
| 661 |

------------------------------------------------------------------------------------------------------------------------------------------------------------------
## SUBSTR(string1, start_position, [length]) <a name=substr></a>
* Cuts out a piece of a string and returns the cut
### Examples 
```
-- Returns the third through fifth values of the Last_Name
SELECT Last_Name, SUBSTR(Last_Name, 3, 3)
FROM Student.Student;
```
------------------------------------------------------------------------------------------------------------------------------------------------------------------

## CONCAT(string1, string2) <a name=concat></a>
* Concatenates two strings.
### Examples 
------------------------------------------------------------------------------------------------------------------------------------------------------------------
## REPLACE(string1, string_to_replace, [replacement_string]) <a name=replace></a>
* Replaces a string with another string
### Examples
```
-- Replace the salutation of Mr. with Sir --
SELECT REPLACE(Salutation, 'Mr.', 'Sir') as Salutation
FROM Student.Student;
```
------------------------------------------------------------------------------------------------------------------------------------------------------------------
## SOUNDEX(string1) <a name=soundex></a>
*Returns Phonetic representation of string
### Examples 
```
-- Sounds like Martin
SELECT Last_Name
FROM Student.Student
Where SOUNDEX(Last_Name) = Soundex('Martin');
```
------------------------------------------------------------------------------------------------------------------------------------------------------------------
## LENGTH(string) <a name=length></a>
* Counts the number of chars in a string
### Examples
```
SELECT Last_Name, LENGTH(Last_Name)
FROM Student.Student;
```
++++++++++++++++++++++++++++++++++

<a name=last>last part</a>
