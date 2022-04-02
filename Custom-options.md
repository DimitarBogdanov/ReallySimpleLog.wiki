RSL comes with a tiny bit of customisation. By a tiny bit I mean that you can really change one thing: whether or not to print the date and time of the logging.

```csharp
Logger logger = new("<some path here>", true);
logger.OutputDatesInConsole = true; // Will show dates in the console (default: false)
logger.OutputDatesInFile = false; // Will NOT show dates in the file log (default: true)
```