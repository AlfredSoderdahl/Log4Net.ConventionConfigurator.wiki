## Welcome to the Log4Net.ConventionConfigurator wiki!

Programmatic Log4Net configuration by convention will pick up all referenced implementations of `IConfigureLogging`.

### Install using Nuget
```
Install-Package Log4Net.ConventionConfigurator
```

### Usage
#### Bootstrapping
Enable programmatic configuration by convention setting the root level to Level.Debug
```c#
ConventionConfigurator.Configure(Level.Debug);
```
#### IConfigureLogging implementations
Implement IConfigureLogging for your different levels, optionally using the supplied AppenderFactory
```c#
public class DebugLogConfig : IConfigureLogging {
    public Level Level => Level.Debug;

    public IEnumerable<IAppender> GetAppenders() {
        return new List<IAppender> {
            AppenderFactory.CreateRollingFileAppender(Level),
            AppenderFactory.CreateColoredConsoleAppender(Level)
        };
    }
}

public class InfoLogConfig : IConfigureLogging {
    public Level Level => Level.Info;

    public IEnumerable<IAppender> GetAppenders() {
        return new List<IAppender> {
            CreateMySuperAppender()
        };
    }

    private IAppender CreateMySuperAppender() {
        var layout = new PatternLayout("%date %-5level %logger - %message%newline");
        layout.ActivateOptions();

        var appender = new LocalSyslogAppender() {
            Threshold = Level,
            Layout = layout
        };

        appender.ActivateOptions();

        return appender;
    }
}
```
