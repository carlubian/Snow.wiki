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