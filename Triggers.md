# Triggers


## Basic Syntax

````
CREATE [OR REPLACE] TRIGGER _(trigger_name)_
[BEFORE | AFTER] (DELETE/UPDATE/INSERT) ON _tableName_

DECLARE
BEGIN
EXCEPTION
END;
```


## Examples

* After an employee record is modified, created a new record.
```
CREATE OR REPLACE TRIGGER test_trigger
AFTER DELETE ON employee_copy

DECLARE

BEGIN
  Insert into Employee_Copy (EMPLOYEE_ID, NAME, SALARY, TITLE)
  VALUES ('666', 'CHAD', '9999', 'Programmer');

END; 
```
