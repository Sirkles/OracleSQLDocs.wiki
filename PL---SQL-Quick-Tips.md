# Quick Tips

## Output
```
set serveroutput on
DBMS_OUTPUT.PUT_LINE('hi' || myVariable);
```

_Prevent Null output_
```
DBMS_OUTPUT.PUT_LINE(NVL(n_var2, 'No Name'));
```

## Declaring Variables:

_Limit digits_
```
 myVariable NUMBER(2,4) := 12.1234;
```
_Set Variable type (VARCHAR or NUMBER) automatically_
```
 n_var2 STUDENT.STUDENT.first_name%TYPE;
```
_Ask User Input_
```
-- the '&' tells the compiler to ask user for input. 
myCost NUMBER :=&input;
```

## Formatting 

_Output value formatted with $_
```
select to_char(sum(revenue), '$999,999.99' )
into revenue
from student.course_revenue;

DBMS_output.put_line('Total Revenue is: ' || revenue);
```

_Concatenate two values into one field_
```
select to_char(lastname || ', ' || firstname)
into name
from student.student
where firstname = 'Chad' and lastname = 'Jensen';

DBMS_output.put_line(name);
```  

## For Loops

_Count up to 5_
```
  FOR Count IN 1..5 LOOP
    DBMS_OUTPUT.PUT_LINE(Count);
  END LOOP;
```
_Loop Backwards_
```
  FOR Count IN reverse 1..10 LOOP
    DBMS_OUTPUT.PUT_LINE(Count);
  END LOOP;
```

## If Statements

```
  IF myValue < 10 THEN
    DBMS_OUTPUT.PUT_LINE('Value is less than 10);
  ELSIF n_avgSal > 10 THEN
     DBMS_OUTPUT.PUT_LINE('Value is greater than 10);
  ELSE 
      DBMS_OUTPUT.PUT_LINE('Value is 10);
  END IF;
```


Exceptions: https://docs.oracle.com/cd/A97630_01/appdev.920/a96624/07_errs.htm