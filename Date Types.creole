= Date Related Functions =

== Basic Function Syntax ==
* TO_Date(string, format)
** Purpose:  Convert a date to a string.
* TO_Char(value, format)
** Purpose:  Convert a string to a date.

=== Function Usage Examples ===

Change display of Date format of column:
{{{
#!SQL

SELECT Col_Date, TO_CHAR(Col_Date, 'MM/DD/YYYY') as "Formatted"
FROM Student.Date_Example;
}}}

Query database based on Date Criteria: 
{{{
#!sql
SELECT Last_name, Registration_Date
FROM Student.Student
WHERE Registration_Date = TO_DATE('22-Jan-2007','DD-MON-YYYY');
}}}

Show Minutes and Seconds on result, but query comparing only Days, Month and Year
{{{
#!sql
SELECT Student_ID, TO_CHAR(Enroll_Date, 'DD-MON-YYYY HH24:MI:SS')
FROM Student.Enrollment
WHERE TRUNC(Enroll_Date) = TO_DATE('07-FEB-2007', 'DD-MON-YYYY');
}}}
Calculate days passed
{{{
#!sql
SELECT TO_DATE('01-JAN-2015', 'DD-MON-YYYY')-TRUNC(sysdate)int, 
                         TO_DATE('01-JAN-2015', 'DD-MON-YYYY')-sysdate dec
FROM Dual;
}}}
Find Future Dates and Times
{{{
#!sql
SELECT TO_CHAR(sysdate, 'MM/DD HH24:MI:SS')as NOW,
TO_CHARr(sysdate +3/24, 'MM/DD HH24:MI:SS') as NOW_PLUS_3hrs,
TO_CHAR(sysdate +1, 'MM/DD HH24:MI:SS') as NOW_PLUS_1day
FROM Dual;
}}}

Return results of Month value from column
{{{
#!SQL
SELECT TO_CHAR(Start_Date_Time, 'DD-MON-YYYY') "Start Date",
                              Extract(MONTH FROM Start_Date_Time) "MONTH"
FROM Student.Section;
}}}

Find Entries that ONLY use inputted Month Value
{{{
#!SQL
SELECT TO_CHAR(Start_Date_Time, 'DD-MON-YYYY') "Start Date"
FROM Student.Section
WHERE Extract(MONTH from start_date_time) = 4;

}}}