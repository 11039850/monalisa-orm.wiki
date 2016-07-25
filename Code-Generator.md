# 代码生成器

* [Java命令行](#Java命令行)
* [maven编译](#maven编译)
* [eclipse插件](#eclipse插件)

## Java命令行

手工执行, 在Java工程中手工调用: DBGeneratorMain. 

```java

	package example.monalisa.db;

	import com.tsc9526.monalisa.orm.tools.generator.DBGeneratorMain;

	public class ModelGenerator {
    	public static void main(String[] args) {
    		//Generate Model classes to directory: src/main/java OR src
	    	DBGeneratorMain.generateModelClass(Test.class); 
	    	
	    	//Generate SQL result classes and interface from sql files
	    	DBGeneratorMain.generateSqlQueryClass();
    	}
    }
```
## maven编译
```xml
		
		<plugins>
			<plugin>
				<artifactId>maven-compiler-plugin</artifactId>
				<version>3.1</version>
				<configuration>
					<source>1.6</source>
					<target>1.6</target>
					<annotationProcessors>
						<annotationProcessor>
							com.tsc9526.monalisa.orm.processor.DBAnnotationProcessor
						</annotationProcessor>
					</annotationProcessors>
				</configuration>
			</plugin>
			<plugin>
				<groupId>org.apache.maven.plugins</groupId>
				<artifactId>maven-resources-plugin</artifactId>
				<version>2.6</version>
				<executions>
					<execution>
						<id>copy-resources</id>
						<phase>compile</phase>
						<goals>
							<goal>copy-resources</goal>
						</goals>
						<configuration>
							<encoding>UTF-8</encoding>
							<outputDirectory>${basedir}/target/classes</outputDirectory>
							<resources>
								<resource>
									<directory>target/generated-sources/annotations</directory>
									<excludes>
										<exclude>**/*.java</exclude>
									</excludes>
									<filtering>false</filtering>
								</resource>
							</resources>
						</configuration>
					</execution>
				</executions>
			</plugin>
		</plugins>
```

## eclipse插件 
<a href="http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=2815718" class="drag" title="Drag to your running Eclipse workspace to install monalisa-eclipse"><img class="img-responsive" src="https://marketplace.eclipse.org/sites/all/themes/solstice/public/images/marketplace/btn-install.png" alt="Drag to your running Eclipse workspace to install monalisa-orm" /></a>

或者

* 直接下载 [plugin](https://github.com/11039850/monalisa-orm/raw/master/plugins/com.tsc9526.monalisa.plugin.eclipse_1.6.0.jar) ,把该文件放到目录: eclipse/plugins
* 重启Eclipse

### 多行语法支持 

插件安装后, 无需配置, 直接支持书写多行字符串。 详情参考：[多行语法](https://github.com/11039850/monalisa-orm/wiki/Multiple-line%20syntax)

使用效果如下图：

![image](https://github.com/11039850/monalisa-orm/raw/master/doc/images/multi_lines.png)

### 一行代码即可生成数据库访问代码 (Ctrl+S 保存， 即可自动生成代码）

* 需要设置工程属性(Properties->Java Compiler), JDK编译版本为1.6或以上.
* 需要设置工程属性(Properties->Java Compiler->Annotation Processing), 开启"annotation processing", 

使用效果如下图：

![image](https://github.com/11039850/monalisa-orm/raw/master/doc/images/db_save.jpg)

### 动态SQL代码自动生成DTO
* 需设置Eclipse (Window->Preferences->Java->Editor->Save Action -> Configure -> monalisa) 启用 @Select 

使用效果如下图：

![image](https://github.com/11039850/monalisa-db/raw/master/doc/images/select_save.jpg)