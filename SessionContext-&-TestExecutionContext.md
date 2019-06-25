There are times when we need to create data and then pass it to subsequent steps in the test execution. 
### Ex:
* Create new user (using random credentials)
* Reset this user state after test execution completes

### Potential solutions:
* One way to accomplish this is to keep passing the relevant information as parameters in various methods. **This can reduce your test readability.**
* Another way is to use static variables which can be accessed from anywhere **- DO NOT USE THIS APPROACH - as this will create problems when executing tests in parallel.**
* **Use TestExecutionContext**

### SessionContext & TestExecutionContext
* Each executing Test has a TestExecutionContext
* SessionContext stores information about all currently executing Tests in form of a map of TestExecutionContext
* Use TestExecutionContext in your test framework to retrieve information about 
> Driver, Device, any information you want to store as part of your test execution
* TestExecutionContext for a test is available only during the lifetime of the test. You cannot share test execution context between different tests

Examples:
* To retrieve TestExecutionContext for the current test:
> TestExecutionContext testExecutionContext = Session.getTestExecutionContext(Thread.currentThread().getId());

* To retrieve the driver for the current test:
> testExecutionContext.getDriver();

* To retrieve the deviceId for the current test:
> testExecutionContext.getDeviceId();

* To retrieve the configuration used for ATD:
> testExecutionContext.getLoadedConfig();

* To add test state to the TestExecutionContext:
> testExecutionContext.addTestState("newuser", "newPassword");

* To retrieve test state to the TestExecutionContext:
> testExecutionContext.getTestState("newuser").toString();
> testExecutionContext.getTestStateAsString("newuser")

