## Project setup
To use Snow in a project, follow these steps:

* Locate the entry point, and make the class extend the ISnowRunnable interface
```cs
class Program: ISnowRunnable
{
    public static void Main(string[] args)
    {
        Console.WriteLine("Hello, World");
    }
}
```
* Implement the Run method required by the interface
```cs
class Program: ISnowRunnable
{
    public static void Main(string[] args)
    {
        Console.WriteLine("Hello, World");
    }

    public void Run(string[]? args)
    {
        
    }
}
```
* Move the contents of Main to the new Run method
```cs
class Program: ISnowRunnable
{
    public static void Main(string[] args)
    {
        
    }

    public void Run(string[]? args)
    {
        Console.WriteLine("Hello, World");
    }
}
```
* Tell Snow to execute the program
```cs
class Program: ISnowRunnable
{
    public static void Main(string[] args)
    {
        SnowRunner.Run(new Program());
    }

    public void Run(string[]? args)
    {
        Console.WriteLine("Hello, World");
    }
}
```

## Remarks
This guide is applicable to any kind of program executable under .NET Standard or one of its compatible frameworks. However, to use Snow in ASP.NET Web apps, some additional steps are required. These steps can be found [here] (TODO)