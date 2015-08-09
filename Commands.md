Once inside a debugging session, the following commands may be used:

* `help` - Prints the help message.

* `restart` - Restarts the process, killing the current one if it is running.

* `break (break <address> [-stack <n>|-goroutine|<variable name>]*)` - Set a breakpoint. Example: `break foo.go:13` or `break main.main`. For the syntax of *address* see [Location Specifiers](Location-specifiers).

* `trace` - Set a tracepoint. Syntax identical to breakpoints.

* `continue` - Run until breakpoint or program termination.

* `step` - Single step through program.

* `next` - Step over to next source line.

* `threads` - Print status of all traced threads.

* `thread $tid` - Switch to another thread.

* `goroutines` - Print status of all goroutines.

* `breakpoints` - Print information on all active breakpoints.

* `print $var` - Evaluate a variable.

* `info $type [regex]` - Outputs information about the symbol table. An optional regex filters the list. Example `info funcs unicode`. Valid types are:
  * `args` - Prints the name and value of all arguments to the current function
  * `funcs` - Prints the name of all defined functions
  * `locals` - Prints the name and value of all local variables in the current context
  * `sources` - Prints the path of all source files
  * `vars` - Prints the name and value of all package variables in the app. Any variable that is not local or arg is considered a package variables
  * `regs` - Prints the contents of CPU registers.

* `stack [ <depth> [ <goroutine id> ] ]` - Prints the stacktrace of the current goroutine, up to `<depth>`. `<depth>` defaults to 10, pass a second argument to print the stacktrace of a different goroutine.

* `exit` - Exit the debugger.
