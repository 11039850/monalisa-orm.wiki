#Multiple-line syntax

![image](https://github.com/11039850/monalisa-core/raw/master/doc/images/multi-lines-usage.png)

1. 任意合法的Java字符串
2. 0-n个空白字符(space,\t, \r, \n)
3. /** 标准的Java文档注释起始符
4. ~或= 指示该段注释为多行字符串 （**注意：** 和/**紧密相连，前面不能有空白字符）
   <br/>~: 忽略多行字符串中的起始地空白行, 并以第一行为标准进行缩进
   <br/>=: 保留多行字符串的完整格式
5. 0-n个空白字符
6. {  多行字符串的开始标记
7. 任意字符串 (**注意：** 如中间包含注释结束符 */ 则需用 *\/  这3个字符替代)
8. }  多行字符串的结束标记
9. 0-n个空白字符
10. */ 标准的Java文档注释结束符

[Plugin Detail](https://github.com/11039850/monalisa-db/wiki/Code%20Generator#eclipse-plugin)

<a href="http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=2815718" class="drag" title="Drag to your running Eclipse workspace to install monalisa-eclipse"><img class="img-responsive" src="https://marketplace.eclipse.org/sites/all/themes/solstice/public/images/marketplace/btn-install.png" alt="Drag to your running Eclipse workspace to install monalisa-db" /></a>

#Example

```java
String lines = ""/**~ {
	SELECT * 
		FROM user
		WHERE name="zzg"
}*/;
System.out.println(lines);
```
```sql
SELECT * 
	FROM user
	WHERE name="zzg"
```
=================================================================
```java
System.out.println("	"/**~ {
	SELECT * 
	FROM user
	WHERE name="zzg"
}*/);
```
```sql
	SELECT * 
FROM user
WHERE name="zzg"
```

=================================================================
```java
String lines = "H"/**~ {
	ello *\/
	{"World!"}  \r\n
}*/;
System.out.println(lines);
```
```sql
Hello */
{"World!"}  \r\n
```

=================================================================
```java
String lines = "H"/**= {
	ello *\/
	"World!"
}*/;
System.out.println(lines);
```
```sql
H
			ello */
			"World!"
```