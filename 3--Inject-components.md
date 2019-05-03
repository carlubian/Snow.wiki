## Inject components
Components can be injected as dependencies into other components or the entry point class. There are two ways to achieve this: using Autowired Properties or Autowired Constructors. These methods are not exclusive, and can be combined at will.

### Autowired Properties
This method is easier and results in fewer lines of code. It is based on class fields and properties marked with the AutowiredAttribute:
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
The fields or properties will be filled by Snow before the rest of the code executes, and, as such, can be used at any point in the class. They can even be marked as readonly for immutability purposes.

Note that autowired fields or properties will never throw a NullReferenceException. If the component is missing or cannot be injected, Snow will throw a different exception during initialization. In this case, no user code will be executed.

### Autowired Constructor
This method is useful if a component requires the use of other components to be initialized, or simply as a matter of style. To use it, write a constructor and mark it with the AutowireConstructorAttribute:
```cs
[Service]
internal class LoggerService
{
    private DateFormatter dateFormatter;

    [AutowireConstructor]
    internal LoggerService(DateFormatter dateFormatter)
    {
        this.dateFormatter = dateFormatter;
    }
}
```
Keep in mind the behavior of Autowired Constructors:
* They will be invoked each time Snow instances the component (once for regular components or multiple times for request-scope components).
* Each component should only have one constructor marked as Autowired. The behavior of Snow when encountering multiple constructor candidates is not defined. (It will likely choose whichever constructor is declared earlier in the file, but it depends on the underlying .NET runtime)
* Autowired Constructors don't have to be public. They can be internal or even private.
* If an Autowired Constructor is found, the static CreateInstance method (if present) will be ignored when instantiating the component.