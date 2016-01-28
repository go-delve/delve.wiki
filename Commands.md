Once inside a debugging session, the following commands may be used:

* `help` - Print the help message.

* `restart` - Restart the process, killing the current one if it is running.

* `break (break <address> [-stack <n>|-goroutine|<variable name>]*)` - Set a breakpoint. Example: `break foo.go:13` or `break main.main`. For the syntax of *address* see [Location Specifiers](Location-specifiers).

* `clear $breakpointID` - Remove select breakpoint.

* `trace` - Set a tracepoint. Syntax identical to breakpoints. Example: `trace foo.go:13 i`

* `continue` - Run until breakpoint or program termination.

* `step` - Single step through program.

* `next` - Step over to next source line.

* `threads` - Print status of all traced threads.

* `thread $tid` - Switch to another thread.

* `goroutines` - Print status of all goroutines.

* `goroutine [<n> [<command>]]` - Print current goroutine without arguments. Switch to a different goroutine with one argument. If a command is specified it will execute it on the specified goroutine. Command must be one of: `frame`, `locals`, `args`, `print` and `list`.

* `frame <n> <command>` - Execute a command on a different stackframe. Command must be one of: `goroutine`, `locals`, `args`, `print` and `list`.

* `breakpoints` - Print information on all active breakpoints.

* `print <expression>` - Evaluate an [[expression|Expressions]].

* `set <variable> <value>` - Change the value of a variable (only implemented for numeric variables).

* `args` - Print the name and value of all arguments to the current function.
  
* `funcs` - Print the name of all defined functions.
  
* `locals` - Print the name and value of all local variables in the current context.
  
* `sources` - Print the path of all source files.
  
* `vars` - Print the name and value of all package variables in the app. Any variable that is not local or arg is considered a package variables.
  
* `regs` - Print the contents of CPU registers.

* `stack [ <depth> ] [ -full ]` - Print the stacktrace of the current goroutine, up to `<depth>` frames (by default 10). With the flag `-full` it will also print, for each stack frame, the value of all its arguments and local variables.

* `list` - list <linespec>.  Show source around current point or provided linespec.

* `exit` - Exit the debugger.