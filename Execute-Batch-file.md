#### General

In General Tab click on `Advanced..` button in order to see the hidden fields.
 * After that please select the check box of `Use custom workspace`.
which allocates a unique "workspace directory for each job on Jenkins.
   * Use custom workspace: `E:\Jenkins_TestNG`
   * Directory : `Display Name`

#### Build

From the `Add Build Step` button select the option: **Execute Windows batch command**
```
run.bat
```
For open console use this:
```
start cmd.exe /c E:\Jenkins_TestNG\run.bat
```

Batch file Source:
```bat
set classpath=bin;lib\*;
java org.testng.TestNG testng.xml
REM (OR)
REM java -cp bin;lib/* org.testng.TestNG testng.xml
```

Code Structure:
```
ProjectName
	bin/.class files
	lib/.jar files
```