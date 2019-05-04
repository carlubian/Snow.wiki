## Create components
Components are the main building block in Snow. They can require and be injected into other components.

Generally speaking, any class that will make use of Snow, be it to request a dependency, to be injected as a dependency itself, or both must be tagged as a component. As an exception, the main class (which extends ISnowRunnable) can request dependencies without being a component (though it can be marked as such).

Components are defined by the use of ComponentAttribute, or other attribute that extends it. Snow provides the ServiceAttribute as an example of this behavior. The difference between these attributes is only for added clarity to the users.
```cs
[Service]
internal class CalculatorService
{
    internal void Sum(int a, int b) => a + b;
}
```
Note that components will always be injected as instances, so static methods are not needed. Snow will handle the initialization of all components calling the default constructor.

Component initialization is normally achieved through the default constructor. If a component requires special initialization logic, you can use a static factory method marked as CreateInstanceAttribute
```cs
[CreateInstance]
internal static Initialize()
{
    // Initialization logic
}
```
Should a component need other components to be initialized, you will need to implement an Autowired Constructor. See the 'Inject components' page for information about this process.

### Use an interface to refer to a specific component
Most other IOC containers allow dependencies to be injected as an interface. Snow does this in the form of Type Aliases.

To use a Type Alias, the desired component should extend an interface that makes sense for it, like:
```cs
interface IDateService
{
    string TodayAsString();
}

[Service]
class DateService : IDateService
{
    public string TodayAsString() => DateTime.Now.ToShortDateString();
}
```
Then, add the TypeAliasAttribute to the component, to let Snow know that this interface can be used to refer to it:
```cs
[Service]
[TypeAlias(typeof(IDateService))]
class DateService : IDateService
{
    public string TodayAsString() => DateTime.Now.ToShortDateString();
}
```
Now, Snow will keep track of both aliases for this component (IDateService and DateService), and both can be used when injecting it as a dependency:
```cs
[Component]
class LogComponent
{
    private IDateService dateService;

    [AutowireConstructor]
    public LogComponent(IDateService dateService)
    {
        this.dateService = dateService;
    }
}
}
```
Keep in mind the behavior of Type Aliases:
* An interface type should only have one component implementation. If Snow encounters multiple components aliasing a single interface, the resulting behavior is not defined. (It can either throw an exception or replace the previously registered alias)
* However, a component can have multiple interfaces as aliases.
* All type aliases of a component must be supertypes or interfaces extended by said component. If a component tries to use an incompatible type as an alias, Snow will throw an exception when initializing it.