# Chapter 022: Debugging, Breakpoints, and Launch Configurations

## Learning goals

Debugging lets you pause a running program and inspect what it is doing. This chapter explains how to start a debug session, set breakpoints, step through code, inspect variables and the call stack, use conditional breakpoints, and create a `launch.json` configuration when the default startup is not enough. Debugging behavior depends on the language runtime and its VS Code debugger extension, so use the language-specific guide when a property or feature differs.

## 1. Run versus debug

Running a program normally lets it execute without pausing. Debugging starts the program with a debugger attached. You can pause at selected lines and inspect values at the moment a problem occurs. VS Code includes debugging support for JavaScript, TypeScript, and Node.js; other languages generally require an appropriate extension and runtime.

Open the project folder and the source file you want to investigate. Open **Run and Debug** from the Activity Bar or use the Command Palette. For a simple supported file, choose **Run and Debug** or press `F5`. If VS Code asks for a debugger type, select the one matching the program. **Run Without Debugging** executes code but does not stop at breakpoints.

## 2. Set and understand a breakpoint

A breakpoint tells the debugger to pause before executing a line. Click the editor gutter beside an executable line, or place the cursor there and press `F9`. A red circle indicates an enabled breakpoint. A disabled breakpoint is gray. A hollow breakpoint can mean the debugger could not bind it to executable code; hover over it to inspect the reason.

Choose a line where the relevant variable already has a value. A breakpoint on a comment or blank line cannot pause execution. For a server application, you may need to send a request or perform an action to reach the code. After starting the debugger, reproduce the behavior that should trigger the breakpoint.

## 3. Step through the program

When execution pauses, VS Code highlights the next line to execute. The debug toolbar provides several controls:

- **Continue (`F5`)**: resume until another breakpoint or program exit.
- **Step Over (`F10`)**: execute the current line without entering a called function.
- **Step Into (`F11`)**: enter a function call when source is available.
- **Step Out (`Shift+F11`)**: finish the current function and return to its caller.
- **Restart**: restart the current debug configuration.
- **Stop (`Shift+F5`)**: end the debug session.

Step slowly and predict what should happen before each action. If a value is unexpected, inspect where it was assigned and how execution reached the current line. The Call Stack records active function calls; selecting a different frame changes which frame's local variables you inspect.

## 4. Inspect variables and evaluate expressions

The Variables section shows values in the selected stack frame. Expand objects to inspect their properties. Hover over a variable in the source editor for a quick value preview. The Watch section lets you track expressions across steps. The Debug Console can evaluate expressions in the paused context when the debugger supports it.

Example JavaScript program with a bug:

```js
function totalAfterDiscount(price, discountPercent) {
  const discount = discountPercent / 100;
  const total = price - discount;
  return total;
}

console.log(totalAfterDiscount(80, 25));
```

The expected result is 60, but this code subtracts `0.25` from 80. Put a breakpoint on `const total`, run the program, and inspect `price`, `discountPercent`, and `discount`. The expression should instead apply the fraction to the price:

```js
const total = price - price * discount;
```

The debugger exposes the calculation error; it does not determine the intended business rule for you.

## 5. Conditional and other breakpoints

A conditional breakpoint pauses only when an expression becomes true. For example, in a loop you might pause when `index === 5` rather than stopping on every iteration. Add one through the gutter context menu or the Breakpoints section. Conditions use the expression syntax of the language, and support varies by debugger.

Some debuggers support hit counts, which pause after a breakpoint has been reached a chosen number of times. Logpoints can record a message without stopping execution when the debugger supports them. These are useful when a pause would disrupt timing or a long loop. Avoid logging secrets or personal data, and remove temporary diagnostic breakpoints when finished.

## 6. Configure `launch.json`

For simple applications, VS Code may run the active file. If your program needs a specific entry point, arguments, environment, working directory, task, or attach process, create `.vscode/launch.json` through **Run and Debug: create a launch.json file**. Select the debugger type and inspect the generated configuration.

Example Node configuration:

```jsonc
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug app",
      "type": "node",
      "request": "launch",
      "program": "${workspaceFolder}/app.js",
      "args": ["--sample"],
      "cwd": "${workspaceFolder}"
    }
  ]
}
```

`name` appears in the configuration dropdown. `type` selects the debugger, `request` describes whether to launch or attach, `program` identifies the entry point, `args` provides application arguments, and `cwd` sets the working directory. Configuration fields depend on debugger type; do not copy Node properties into Python or C# configuration without checking that debugger's documentation.

An `attach` configuration connects to an already running process that was started with the appropriate debug support. It does not start that application. Confirm the process, port, and permissions before attaching. A `preLaunchTask` can run a build or preparation task before launch; it must match a task label in `tasks.json`.

## 7. Debug tests and browser code

Many language extensions let you debug a selected test from the Testing view or test editor controls. A test-specific debug configuration may need different arguments or environment values from the main application. Read the extension's testing guide if the test runner launches a child process or uses a special interpreter.

Browser debugging also depends on the browser/runtime setup and project configuration. VS Code's documentation covers supported browsers and an integrated browser option. Confirm the debugger type and the URL or entry point. Source maps may be needed to relate generated JavaScript to the original TypeScript or bundled source.

## 8. Troubleshooting

### Breakpoint does not stop execution

Use **Start Debugging**, not **Run Without Debugging**. Verify the breakpoint is enabled and on executable code, trigger the relevant path, and confirm the correct file/configuration is running. For compiled output, check source maps or debug symbols.

### The wrong application starts

Inspect `program`, `cwd`, `args`, and the selected configuration. Confirm that `${workspaceFolder}` points to the folder you expect and that the source file is part of the running project.

### No debug configuration is available

Open a folder/workspace, ensure `launch.json` has a valid `configurations` array, and install/enable the debugger extension for the language. A malformed JSON file or unsupported setting can prevent a configuration from appearing.

### Variables show unexpected values

Check the selected Call Stack frame, pause before or after the relevant assignment as needed, and inspect the actual execution path. Optimized builds or debugger limitations may hide values. Reproduce with a development build where appropriate.

## Exercises

1. Use the discount example above. Set a breakpoint and record the values of all three variables when execution pauses.
2. Fix the calculation and rerun the program. Verify the output is 60.
3. In a small loop, set a conditional breakpoint that triggers only for the fifth item.
4. Create a launch configuration with a clear name, correct entry file, workspace working directory, and one harmless argument.
5. Explain why a hollow breakpoint may not be active.

## Exercise answers

1. At `const total`, `price` is `80`, `discountPercent` is `25`, and `discount` is `0.25`. The original formula returns `79.75`.
2. Use `price - price * discount`; the result is `80 - 20`, or `60`.
3. For a zero-based loop index, a condition such as `index === 4` triggers on the fifth item. Adapt to the loop's variable and debugger expression syntax.
4. In `.vscode/launch.json`, set `name`, a valid `type`, `request: "launch"`, the real program path, `cwd: "${workspaceFolder}"`, and an `args` array. Check the selected debugger's schema.
5. The line may not be executable, the debugger may not support the source, source maps may not match, or the program may not have loaded that file. Hover over the marker and consult debugger output.

## Challenge: find a loop boundary bug

Create a function that finds the largest number in an array but accidentally skips the final element. Add a breakpoint in the loop, inspect the index and current maximum, and step through a test array whose largest number is last. Correct the loop and verify with an ordinary test as well as the debugger.

### Challenge solution

One incorrect loop is `for (let i = 0; i < values.length - 1; i++)`. It excludes the last array element. Change the condition to `i < values.length`, initialize the maximum carefully for an empty array according to the function's contract, and test arrays such as `[3, 4, 9]`, `[9, 4, 3]`, and `[]`. Pause at the loop condition and inspect `i` and the current maximum. The debugger helps reveal the skipped index, while the tests verify the behavior after the fix.

## Key takeaways

- Breakpoints pause before a line executes; step controls reveal execution order.
- Inspect the correct stack frame and values at the time of the bug.
- Use `launch.json` for repeatable startup settings, and follow the debugger's schema.
- A breakpoint or generated configuration is not proof that behavior is correct; run tests and verify the result.

## References

- [Debug code with Visual Studio Code](https://code.visualstudio.com/docs/debugtest/debugging)
- [Configure debugging](https://code.visualstudio.com/docs/debugtest/debugging-configuration)
- [Debugging quickstart](https://code.visualstudio.com/docs/debugtest/quickstart)
- [Debug browser applications](https://code.visualstudio.com/docs/nodejs/browser-debugging)
