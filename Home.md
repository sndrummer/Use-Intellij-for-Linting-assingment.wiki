# Importing Eclipse Projects with Intellij
## Linter
***Disclaimer**: Intellij does not have AST View plugin for the ui but all the org.eclipse.jdt.core.dom.ASTNode packages work fine when importing into Intellij. [PsiViewer](https://plugins.jetbrains.com/plugin/227-psiviewer) plugin for Intellij is pretty dang close to AST view and will give you a good visualization. The differences in DOM tree structure can be easily found while you're debugging. 

### Step 1
Make changes to the .gitignore by adding: 
```
.idea/
.settings/
.classpath
.project
*.iml
/target/
pom.xml
```
That way you don't conflict with eclipse cancer.
Still may have to import files into eclipse once finished to make sure everything works.

### Step 2
Open project with Intellij,
* Change pom file's **build** section to:
```
    <build>
        <sourceDirectory>src/main/java</sourceDirectory>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>3.8.0</version>
                <configuration>
                    <source>1.8</source>
                    <target>1.8</target>
                </configuration>
            </plugin>
        </plugins>
    </build>
```    
Then import changes when prompted

### Step 3
* Make sure everything is set to Java 8 (1.8) or whatever version you're using. 
* Verify project structure by going to **file->project structure->modules**
* Make sure source folder is changed from **src** to **src\main\java**
* And the test folder is **src\test\java**

![src](https://raw.githubusercontent.com/sndrummer/Use-Intellij-for-Linting-assingment/master/src.PNG)


### Step 4
* Now make sure the java target bytecode matches what you are using:
**Settings->Build, Execution, Deployment->Compiler->Java compiler** then set target bytecode version to 8

![bc](https://raw.githubusercontent.com/sndrummer/Use-Intellij-for-Linting-assingment/master/bytecode.PNG)

### Step 5
* Invalidate caches and restart if necessary.