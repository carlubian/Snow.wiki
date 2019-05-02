## Inject components
Components can be injected as dependencies into other components or the entry point class. To do so, create a field or property of the appropriate type and mark it as AutowiredAttribute:
```cs
class Program : ISnowRunnable
{
    . . .

    [Autowired]
    private CalculatorService Calculator;

    public void Run(string[]? args)
    {
        
    }
}
```
The field or property will be filled by Snow before the rest of the code executes, and, as such, can be used at any point in the class.
```cs
class Program : ISnowRunnable
{
    . . .

    [Autowired]
    private CalculatorService Calculator;

    public void Run(string[]? args)
    {
        var result = Calculator.Sum(5, 3);
    }
}
```
Note that autowired fields or properties will never throw a NullReferenceException. If the component is missing or cannot be injected, Snow will throw a different exception during initialization. In this case, no user code will be executed.