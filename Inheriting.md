You might want to make something more out of RSL. You can inherit the `Logger` class to do so:

```csharp
public class CustomLogger : Logger
{
    public override void Info(object? content)
    {
        // ...
    }
}
```

You have access to the following two methods:
```csharp
Log(string tag, ConsoleColor color, params object[]? content)
Log(string tag, ConsoleColor color, object? content)
```
(They do the same thing, the first one calls the latter with the array joined with `, ` as a separator)

These methods are what RSL uses behind the scenes to log. If you just want to add a new tag, or change another one (e.g. make the INFO tag be cyan and not white), you can call them, instead of reinventing the wheel.

```csharp
public override void Info(params object[]? content) => this.Log("INFO", ConsoleColor.Cyan, content);
public override void Info(object? content)          => this.Log("INFO", ConsoleColor.Cyan, content);
// Make sure to override both!
```