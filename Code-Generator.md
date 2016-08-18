# Code generator

* [Java Build](#Java Build)
* [Maven Build](#Maven Build)
* [Eclipse Plugin](#eclipse插件)

## Java Build

For example:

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
## Maven Build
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

##  <span id="eclipse插件">Eclipse Plugin</span>
<a href="http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=2815718" class="drag" title="Drag to your running Eclipse workspace to install monalisa-eclipse"><img class="img-responsive" src="https://marketplace.eclipse.org/sites/all/themes/solstice/public/images/marketplace/btn-install.png" alt="Drag to your running Eclipse workspace to install monalisa-orm" /></a>

OR

* Download [plugin](https://github.com/11039850/monalisa-orm/raw/master/plugins/com.tsc9526.monalisa.plugin.eclipse_1.6.0.jar) ,Place the jar to : eclipse/plugins
* Restart Eclipse

### Multiline Strings 

Plugin installed, you can write multiline strings. For detail: [Multiline Syntax](https://github.com/11039850/monalisa-orm/wiki/Multiple-line%20syntax)

Effect as shown below:

![image](https://github.com/11039850/monalisa-orm/raw/master/doc/images/multi_lines.png)


### Auto generate the model classes (Saved: Ctrl+S）

* Need setup project properties(Properties->Java Compiler), JDK compile version >= 1.6 
* Need setup project properties(Properties->Java Compiler->Annotation Processing), Enable option: "annotation processing", 

Effect as shown below:

![image](https://github.com/11039850/monalisa-orm/raw/master/doc/images/db_save.jpg)

### Auto generate DTOs according the SQL code
* Need setup eclipse (Window->Preferences->Java->Editor->Save Action -> Configure -> monalisa), Enable option: @Select 

Effect as shown below:

![image](https://github.com/11039850/monalisa-db/raw/master/doc/images/select_save.jpg)