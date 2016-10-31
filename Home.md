Welcome to the kargoProject wiki! <br>

_Design and configuration:_ <br>
a. Platform: Mac OSX <br>
b. Stack: chrome, JDK 1.8, Selenium 3.0.1 <br>
c. Script is designed using  Junit & Page Object Pattern <br>
d. Required drivers are saved in its support directory, please make sure dependencies are correctly pointed <br>
e. Sample.txt file is provided to pass keyword to script <br>
f. Its a prototype to show basic implementation of Junit & Page Object Pattern framework <br>
g. Test Script follows the step provided in form of 2 Tests along with validations  <br>

_Run:_  <br>
This Project can be executed via two modes <br>

a. Using Ide like Intelij <br>
1. Download complete code to identified workspace base that will include dependent Jar(s) and driver for execution <br>
2. If using Initelij set the TestRunner parameter [Program Argument] to `$MODULE_DIR$/src/resources `and Working Directory to `$MODULE_DIR$ ` <br>
3. Select TestRunner and execute  <br>

b. Through Terminal <br>
1. Extract content for Terminal.zip in to <workspace directory> <br>
2. Execute below command: <br>
`java -cp <Working Directory>/KargoProject.jar:<Working Directory>/junit-4.12.jar:<Working Directory>/hamcrest-core-1.3.jar:<Working Directory>/selenium-server-standalone-3.0.1.jar junit.textui.TestRunner com.test.testCases.WhenAUserSearchesOnGoogle ` <br>

_Result:_ <br>
A simple one liner result will be generated describing how many test pass [expect 2], and if fail what was the cause