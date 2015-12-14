## Calling a JavaScript function from .NET

You can also call a JavaScript function from .NET.

```c#
var engine = new Jurassic.ScriptEngine();
engine.Evaluate("function test(a, b) { return a + b }");
Console.WriteLine(engine.CallGlobalFunction<int>("test", 5, 6));
```

This code outputs "11" to the console.


Next tutorial: [[Exposing a .NET class to JavaScript|expose-net-class]]
