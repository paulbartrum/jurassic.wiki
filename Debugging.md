Jurassic supports the integrated debugging that Visual Studio affords .NET programs.

![Visual Studio debugging javascript](debugging.png)

However, the following features are not supported:
* Locals window
* Watch window
* Friendly names in the Call Stack window

To enable debugging, set the `EnableDebugging` property of the `ScriptEngine` to true.  This will allow debugging within Visual Studio, but it also has the following negative consequences:
* Code generated with `EnableDebugging` turned on can not be garbage collected.  The more scripts you run, the more memory your program will use.
* Generated code will be somewhat slower.
Therefore, do not enable this option for production code.

Tip: to stop at a breakpoint programmatically (from within JavaScript), use the `debugger` statement (see [MSDN](http://msdn.microsoft.com/en-us/library/0bwt76sk) for more details).
