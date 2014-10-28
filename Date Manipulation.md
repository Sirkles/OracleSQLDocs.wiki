# Date Related Functions 

| <a href='#format'> Formatting </a> | <a href='#calc'> Calculate Dates </a> |<a href='#query'> Query Date Matches </a>
|:---|:---|:---|


## Date Related Functions  
* TO_DATE(string, fo-rm-at)
   * Purpose:  Convert a date to a string.
* TO_Char(value, fo-rm-at)
   * Purpose:  Convert a string to a date.
* <a href='#months'>  ADD_MONTHS(DATE, (+/-)numMonths) </a>
   * **Easily add months to date**
* <a href='#days'> TO_DATE(DATE, 'FO-RM-AT') operator (+/-)numDays  </a>
   * **Easily add/subtract days**

<a name=format></a>
## Formatting 
_Change display of Date format of column:_
```
SELECT Col_Date, TO_CHAR(Col_Date, 'MM/DD/YYYY') as "Formatted"
FROM Student.Date_Example;
```

_Show Minutes and Seconds on result, but query comparing only Days, Month and Year_
```
SELECT Student_ID, TO_CHAR(Enroll_Date, 'DD-MON-YYYY HH24:MI:SS')
FROM Student.Enrollment
WHERE TRUNC(Enroll_Date) = TO_DATE('07-FEB-2007', 'DD-MON-YYYY');
```
***

<a name=calc></a>
## Calculating Dates

_Calculate days passed_
```
SELECT TO_DATE('01-JAN-2015', 'DD-MON-YYYY')-TRUNC(sysdate)int, 
                         TO_DATE('01-JAN-2015', 'DD-MON-YYYY')-sysdate dec
FROM Dual;
```

_Future Dates and Times_
```
SELECT TO_CHAR(sysdate, 'MM/DD HH24:MI:SS')as NOW,
TO_CHARr(sysdate +3/24, 'MM/DD HH24:MI:SS') as NOW_PLUS_3hrs,
TO_CHAR(sysdate +1, 'MM/DD HH24:MI:SS') as NOW_PLUS_1day
FROM Dual;
```
<a name=days></a>

_Easily add/subtract days from current date_
```
Select TO_date('02-MAR-14', 'DD-MON-YYYY') - 10
from dual;
```
<a name=months></a>

_Easily add/subtract months from current date_
```
Select ADD_MONTHS('02-MAR-14',-1) 
FROM Dual;
```
***
<a name=query></a>
## Querying Data 

_Today's Date_
```
Select TO_CHAR(SYSDATE, 'MONTH DD, YYYY') as "Current Date"
From Dual;
```

_Query database based on Date Criteria_
```
SELECT Last_name, Registration_Date
FROM Student.Student
WHERE Registration_Date = TO_DATE('22-Jan-2007','DD-MON-YYYY');
```

_Return results of Month value from column_
```
SELECT TO_CHAR(Start_Date_Time, 'DD-MON-YYYY') "Start Date",
                              Extract(MONTH FROM Start_Date_Time) "MONTH"
FROM Student.Section;
```

_Find Entries that ONLY use inputted Month Value_
```
SELECT TO_CHAR(Start_Date_Time, 'DD-MON-YYYY') "Start Date"
FROM Student.Section
WHERE Extract(MONTH from start_date_time) = 4;
```

_List number of students enrolled on January 30, 2007_
```
SELECT count(*) as "Students enrolled on 1/30/2007"
FROM Student.Enrollment
where trunc(enroll_date) = '30-JAN-2007';
```

_Count Days that started between April 7th, and April 30th_
```
Select Start_Date_Time, Count(*) 
From Student.Section
Where TRUNC(Start_Date_Time) BETWEEN To_Date('07-April-07') and to_date('30-April-07')
group by start_date_time;
```
