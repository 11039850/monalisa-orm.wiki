# Code generator

## java command

Call DBGeneratorMain in your java project.

```java

	package example.monalisa.db;

	import com.tsc9526.monalisa.core.generator.DBGeneratorMain;

	public class ModelGenerator {
    	public static void main(String[] args) {
    		//Generate Model classes to directory: src/main/java OR src
	    	DBGeneratorMain.generateModelClass(Test.class); 
	    	
	    	//Generate SQL result classes and interface from sql files
	    	DBGeneratorMain.generateSqlQueryClass();
    	}
    }
```
## maven compile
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
							com.tsc9526.monalisa.core.processor.DBAnnotationProcessor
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

## eclipse plugin 
<a href="http://marketplace.eclipse.org/marketplace-client-intro?mpc_install=2815718" class="drag" title="Drag to your running Eclipse workspace to install monalisa-eclipse"><img class="img-responsive" src="https://marketplace.eclipse.org/sites/all/themes/solstice/public/images/marketplace/btn-install.png" alt="Drag to your running Eclipse workspace to install monalisa-db" /></a>

* Download [plugin](https://github.com/11039850/monalisa-core/raw/master/plugins/com.tsc9526.monalisa.plugin.eclipse_0.8.0.jar) and place to eclipse/plugins directory
* Restart eclipse

### Support written multiple-line syntax in the Java code. 
[Multiple-line syntax](https://github.com/11039850/monalisa-db/wiki/Multiple-line%20syntax)

![image](https://github.com/11039850/monalisa-db/raw/master/doc/images/multi_lines.png)

### Using the database takes only 1 line of code
* Ensure Annotation Processing enabled (Properties->Java Compiler)
![image](https://github.com/11039850/monalisa-db/raw/master/doc/images/db_save.jpg)

### Support dynamic SQL code auto to result class
* Ensure @Select checked (Preferences->Java->Editor->Save Action -> Configure -> monalisa)
![image](https://github.com/11039850/monalisa-db/raw/master/doc/images/select_save.jpg)
