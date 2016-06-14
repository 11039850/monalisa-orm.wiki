#Multiple-line syntax

![image](https://github.com/11039850/monalisa-core/raw/master/doc/images/multi-lines-usage.png)

1. any legal Java string
2. 0-n white-space characters (space,\t, \r, \n)
3. /** standard Java documentation comment start characters
4. ~ or = indicates which note that multiline strings (*Note*: ** and ~ are closely linked, not preceded by white-space characters)
<Br/> ~: ignore initial blank lines in a multiline string, standards of conduct and first indent
<Br/> =: keep full format for multiline strings
5. 0-n a white-space character
6. { multiline string start flag
7. any string (*Note*: If the Middle contains a comment terminator */ you will need to *\/ the 3 character substitution)
8. } multiline string end flag
9. 0-n white-space characters
10. */ standard Java documentation comment terminator flag
   
Plugins are installed, you can follow the above syntax for writing a multiline string.

<a href="http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=2815718" class="drag" title="Drag to your running Eclipse workspace to install monalisa-eclipse"><img class="img-responsive" src="https://marketplace.eclipse.org/sites/all/themes/solstice/public/images/marketplace/btn-install.png" alt="Drag to your running Eclipse workspace to install monalisa-db" /></a>

 
# References
Video reference ([Youtube] (http://www.youtube.com/watch?v=3qpr0J7D7cQ) and [YouTube] (http://v.youku.com/v_show/id_XMTU0ODk1MzA2MA==.html)).

In order to facilitate writing, video set in the Eclipse Java Editor templates named mline, so just need to enter in a Java Editor mline, will automatically insert the multiple-line syntax, very convenient.

_Template setting method: Windows->Preferences->Java->Editor->Templates on the right new a name: mline, input:_ 

`""/**~{${cursor}}*/`

**Special Note:**
Move mouse on the light red areas, you can see the original Java code.

![image](https://github.com/11039850/monalisa-db/raw/master/doc/images/multi_lines_01.png)

If the editor does not appear light red areas on the left, the multiple-line syntax is not in force, actually received will be the empty string. This may be outside of your Eclipse editor to write (or use a non-Java Editor to open and save), and only in the Eclipse environment, resave it with the Java Edito. 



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