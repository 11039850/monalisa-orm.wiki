![image](https://github.com/11039850/monalisa-core/raw/master/doc/images/multi-lines-usage.png)

1. any legal java string
2. 0-n white-space characters (space,\t, \r, \n)
3. /** standard java documentation comment start flag
4. ~ or = indicates that multiline strings (*Note*: ** and ~ are closely at the order, no space)
<Br/> ~: Ignore blank lines at the beginning and the first non-blank line as the indenting standards
<Br/> =: Keep full format
5. ! [option] Indicates multiline string can contain variables that start with $. 
<Br/> $var or ${var} or ${Java program code fragment}
<Br/> $$xyz means string: $xyz
6. 0-n white-space characters
7. { multiline string start flag
8. any text content(*Note*: If text content contains end flag: */ then use: *&#92;/  instead)
9. } multiline string end flag
10. 0-n white-space characters
11. */ standard java documentation comment end flag
   
Plugin installed, you can follow the above syntax for writing multi-line strings. [plugin detail](https://github.com/11039850/monalisa-orm/wiki/Code-Generator#eclipse-plugin)

<a href="http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=2815718" class="drag" title="Drag to your running Eclipse workspace to install monalisa-eclipse"><img class="img-responsive" src="https://marketplace.eclipse.org/sites/all/themes/solstice/public/images/marketplace/btn-install.png" alt="Drag to your running Eclipse workspace to install monalisa-db" /></a> 

![image](https://github.com/11039850/monalisa-orm/raw/master/doc/images/mlines.gif)

 
# References

In order to easy writting, please setup Java editor templates, so just need to input "mline", it will automatically insert the multiple-line syntax!

_Template setting: Windows->Preferences->Java->Editor->Templates, create new name: mline, input:_ 

`""/**~{${cursor}}*/`

![image](https://github.com/11039850/monalisa-core/raw/master/doc/images/mlines_setup.jpg)

**Special Note:**
Move mouse on the light red areas, you can see the original java code.

![image](https://github.com/11039850/monalisa-db/raw/master/doc/images/multi_lines_01.png)

# Example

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

<hr>

```java
String name="zzg";
System.out.println(""/**~!{
	This is an example with var$:
	name="$name" OR name=${name} OR ${"zzgA".equals(name)?"A":"B"}
}*/);
```
```sql
This is an example with var$:
name="zzg" OR name=zzg OR B
```

<hr>

```java
System.out.println("	"/**~{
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

<hr>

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

<hr>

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