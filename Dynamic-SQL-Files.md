# Dynamic SQL Files
* Create sql file： demo.jsp (suffix with ".jsp" or ".mql"), place it into project folder: sql
* Open with jsp editor, for example:
```jsp
	
	<%@page import="example.monalisa.db.Test"%>
	<%@page import="com.tsc9526.monalisa.core.query.Args"%>
	<%@page import="com.tsc9526.monalisa.core.query.Query"%>
	<%@page language="java" pageEncoding="utf-8"%>
	
	<%
		//Definition of the 2 parameters only for IDE editing
		Query q=new Query(); 
		Args args=new Args();
	%> 
	<query namespace="example.monalisa.sql.Demo" db="<%=Test.class%>"> 
		<q id="findUserByName" resultClass="ResultDemo"> 
			<%{	
				//get called parameters use args.pop();
				String name     =args.pop();
			%>
				SELECT * FROM user 
				<%if(name==null){%>
					WHERE name='zzg'
				<%}else{%> 
					WHERE name like $name
				<%}%>	
			<%}%>
		</q>
		<q id="findAllUsers">
			SELECT * FROM user
		</q> 
	</query>
```
* Run DBGeneratorMain.generateSqlQueryClass()
* Invoke generator code like this: 
```java

	Query q=example.monalisa.sql.Demo.findUserByName("zzg"); 
	ResultDemo r=q.getResult(ResultDemo.class);
	...
```