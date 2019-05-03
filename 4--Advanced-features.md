## Advanced features
Some features of Snow that are not apparent on the first use.

## Component scope
By default, Snow will initialize each component once, and use the same instance for all subsequent injections. This means that state is shared across all occurrences of a component.

For example, a component such as this:
```cs
[Component]
public class TrickyComponent
{
    private int num = 0;

    public void Call()
    {
        Console.WriteLine(++num);
    }
}
```
When used in this manner:
```cs
class Program : ISnowRunner
{
    . . .

    [Autowired]
    private TrickyComponent cmp1;
    [Autowired]
    private TrickyComponent cmp2;

    public void Run(string[]? args)
    {
        cmp1.Call();
        cmp2.Call();
    }
}
```
Will produce the following output:
```
1
2
```
Note that this behavior persists even if cmp1 and cmp2 are spread across different classes.

If you prefer a component to use new instances each time it is injected, tag it as RequestScopeAttribute:
```cs
[Component]
[RequestScope]
public class TrickyComponent
{
    private int num = 0;

    public void Call()
    {
        Console.WriteLine(++num);
    }
}
```
Now, Snow will create a fresh instance on each Autowired occurrence. In the previous example, the output will now be:
```
1
1
```

## Nested components
An injectable component can use dependency components itself. Snow follows this logic when setting up an app:
1. Create a new instance of each class marked with ComponentAttribute. If the component has an Autowired Constructor, look for or instantiate its dependencies in a deep-first pattern.
2. Find each AutowiredAttribute found within all component classes, and fill them with the previously created instances.
3. When dealing with RequestScope components, steps 1 and 2 are performed each time the component is injected.
```cs
[Service]
internal class StatusService
{
    [Autowired]
    private DateFormatter formatter;

    internal void LogStatus()
    {
        Console.WriteLine($"{formatter.Format(DateTime.Now)} Status seems fine.");
    }
}

[Component]
internal class DateFormatter
{
    internal string Format(DateTime date)
    {
        return date.ToShortDateString();
    }
}
```