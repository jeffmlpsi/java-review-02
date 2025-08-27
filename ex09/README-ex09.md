README.md

Required:
1. **Create the Java project from the command line** (no build tools, manual compile & run).
2. **Create the Java project using Gradle** (basic Gradle setup and build).

If you use VS Code, do 3 and  4:
3. **Create the Java project in VSCode** (manually or via project templates).
4. **Create the Java project in VSCode using the Gradle plugin** (integrated build and run).
If you use IntelliJ do 5 and 6
5. **Create the Java project using IntelliJ IDEA** (standard Java project).
6. **Create the Java project as a Gradle project in IntelliJ IDEA** (integrated Gradle support).
If you use a different environment, do 7 and 8
7. **Create the Java project using your environment** (standard Java project).
8. **Create the Java project as a Gradle project in using your environment** (integrated Gradle support).

**Your two of your projects can use this code**
Filename: `ex09.java`
    ```java
    public class Ex09 {
       public static void main(String[] args) {
           System.out.println("ex02 UCSC!");
       }
       public void SayHi() {
            return "Hi";
       }
    }
    ```

**Command compile**
    ```bash
    javac ex09.java
    ```
**Command line run**
    ```bash
    java ex09.java
    ```

**Gradle**
    gradle init --type java-application
        #fill in gradle options
    gradle build
    replace the code gradle generate for the app with class Ex09
    replace the test code grade generates with a simple test case that calls Ex09 - SayHi


