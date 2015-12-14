## Calling a single .NET method from JavaScript

You can call any .NET from JavaScript using the `SetGlobalFunction` API.  For example:

```c#
var engine = new Jurassic.ScriptEngine();
engine.SetGlobalFunction("test", new Func<int, int, int>((a, b) => a + b));
Console.WriteLine(engine.Evaluate<int>("test(5, 6)"));
```
This code will output "11" to the console.

Note the following:
* The delegate parameter types and return type must all be [[supported|supported-types]].
* An exception thrown within the provided delegate cannot be caught within JavaScript (unless it is a *JavaScriptException*).
* The above example will not work in Silverlight because of security restrictions.  To fix it, pass a delegate to a public method.

Next tutorial: [[Calling a JavaScript function from .NET|call-function]]
