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

If a component requires initialization, it can be achieved in two ways:
* Implement a public parameterless constructor
```cs
public ComponentName()
{
    // Initialization logic
}
```
* Use a static factory method marked as CreateInstanceAttribute
```cs
[CreateInstance]
internal static Initialize()
{
    // Initialization logic
}
```
Note that, in any case, initialization methods cannot take parameters as input.