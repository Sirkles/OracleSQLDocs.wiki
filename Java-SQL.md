# Java SQL


***


## Connecting to the Database:
```
		try{
			Connection conn = DriverManager.getConnection("jdbc:oracle:thin:@classdb.jccc.edu:1521/cs260", "USERNAME", 
					"PASSWORD");
			System.out.println("Connected");
		}
		catch(Exception e){
			e.printStackTrace();
		}
```

## Basic SQL Query

```
        Statement myStatement= conn.createStatement();
	ResultSet rs = myStatement.executeQuery("Select course_no From student.course");
```
