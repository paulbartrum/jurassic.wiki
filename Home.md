## What is Jurassic?

Jurassic is an implementation of the ECMAScript language and runtime. It aims to provide the best performing and most standards-compliant implementation of JavaScript for .NET. Jurassic is not intended for end-users; instead it is intended to be integrated into .NET programs. If you are the author of a .NET program, you can use Jurassic to compile and execute JavaScript code.

## Features
* Supports all ECMAScript 3 and ECMAScript 5 functionality, including ES5 strict mode
* Well tested - passes over five thousand unit tests (with over thirty thousand asserts)
* Simple yet powerful API
* Compiles JavaScript into .NET bytecode (CIL); not an interpreter
* Deployed as a single .NET assembly (no native code)
* Basic support for integrated debugging within Visual Studio
* Uses light-weight code generation, so generated code is fully garbage collected
* Tested on .NET 3.5, .NET 4 and Silverlight

## Usage

### Basic Hosting Scenarios
* [[Evaluating an expression|evaluating-expressions]]
* [[Executing a script|executing-script]]
* [[Accessing and modifying global variables|global-variables]]
* [[Using the console API|console-api]]

### Advanced Hosting Scenarios
* [[Calling a single .NET method from JavaScript|call-method]]
* [[Calling a JavaScript function from .NET|call-function]]
* [[Exposing a .NET class to JavaScript|expose-net-class]]
* [[Loading a script from a custom source|load-script]]
* [[Threading and concurrency|concurrency]]

### Other Topics
* [[Debugging|debugging]]
* [[Supported types|supported-types]]
* [[Compatibility mode|compatibility-mode]]
* [[Performance tips|performance-tips]]
* [[Non-standard and deprecated functions|non-standard-deprecated-functions]]

## See Also
* [[Conformance|conformance]]
* [[Benchmarks|benchmarks]]
* [[Future plans|future-plans]]