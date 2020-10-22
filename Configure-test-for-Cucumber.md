## Changes required in your test framework

1. Main runner class should look like this 

```
import io.cucumber.testng.CucumberOptions;
import org.testng.annotations.DataProvider;

@CucumberOptions(
        plugin = {
                "com.cucumber.listener.CucumberScenarioReporterListener",
                "com.cucumber.listener.CucumberScenarioListener",
        })
    public class RunCukes extends AbstractTestNGCucumberTests {
    public RunCukes() {
        System.out.printf("ThreadID: %d: RunCucumberTest%n", Thread.currentThread().getId());
    }

    @Override
    @DataProvider(parallel = true)
    public Object[][] scenarios() {
        System.out.printf("ThreadID: %d: in overridden scenarios%n",
                Thread.currentThread().getId());
        Object[][] scenarios = super.scenarios();
        System.out.println(scenarios);
        return scenarios;
    }
}

```

If you want to add additional types of reports to be generated, you can add the same in the CucumberOptions, along with the plugins
Example:
```
@CucumberOptions(
        plugin = {
                "com.cucumber.listener.CucumberScenarioReporterListener",
                "com.cucumber.listener.CucumberScenarioListener",
                "html:target/results.html",
                "message:target/results.ndjson",
                "timeline:target/timline"
        })

```

2. Make sure to change the framework property at the `config.properties` file to cucumber
```
FRAMEWORK=cucumber
```

## Run Test from CommandLine

To run the cucumber tests sequentially
```
Platform=android mvn clean -Dtest=RunCukes test 
```

To run the cucumber tests in parallel, say on 3 connected devices,
```
Platform=android mvn clean -Dtest=RunCukes -Ddataproviderthreadcount=3 test 
```