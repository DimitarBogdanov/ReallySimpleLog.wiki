RSL lives up to its name. Using it is as simple as this:

```csharp
// Obviously adding the reference
using ReallySimpleLog;
```

```csharp
// Make a logger
Logger logger = new Logger(null, true);
// First argument is the path to log to. It can be null if you don't want file logging.
// Second argument is whether or not to log to the console.

// That's it! You can use the logger now.
logger.Info("Hello, world!");
```

It's literally two lines. If that's not really simple, then I don't know what is. :P