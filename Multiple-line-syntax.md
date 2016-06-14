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
   
插件安装后，即可按上述语法书写多行字符串.

<a href="http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=2815718" class="drag" title="Drag to your running Eclipse workspace to install monalisa-eclipse"><img class="img-responsive" src="https://marketplace.eclipse.org/sites/all/themes/solstice/public/images/marketplace/btn-install.png" alt="Drag to your running Eclipse workspace to install monalisa-db" /></a>

 

#使用参考
视频参考([Youtube](http://www.youtube.com/watch?v=3qpr0J7D7cQ) 和[优酷](http://v.youku.com/v_show/id_XMTU0ODk1MzA2MA==.html) ).  
  
为了方便书写， 视频里在Eclipse中设置了Java编辑模板命名为mline， 这样只需要在Java编辑器下输入 mline ，就会自动插入多行语法， 很方便。 

_模板的设置方法： Windows->Preferences->Java->Editor->Templates  在右边new一个name为： mline， 内容为： ""/**~{${cursor}}*/_

**特别说明：**

![image](https://github.com/11039850/monalisa-db/raw/master/doc/images/multi_lines_01.png)

如果编辑器左边未出现浅红色区域， 则表示多行语法未生效， 实际得到的将会是空字符串。 这可能是你在Eclipse的编辑器外书写（或使用非Java编辑器打开的并保存的），这时只需要在Eclipse的环境，用Java编辑器重新保存一下就可以看到编辑器左边的浅红色区域了。 鼠标移上去， 就能看到原始的Java代码。
 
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