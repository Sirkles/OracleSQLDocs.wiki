# Examples:

_Find the students who are not enrolled in any classes._
```
Select student_id
From student.student
Where  student_id NOT IN (select student_id from student.enrollment);
```
