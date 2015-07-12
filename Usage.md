The debugger can be launched in three ways:

* Compile, run, and attach in one step:

	```
	$ dlv run
	```

* Run program with tracepoints set at functions matching [regexp]:

	```
	$ dlv trace [regexp]
	```

* Compile test binary, run and attach:

	```
	$ dlv test
	```

* Provide the name of the program you want to debug, and the debugger will launch it for you.

	```
	$ dlv path/to/program
	```

* Provide the pid of a currently running process, and the debugger will attach and begin the session.

	```
	$ sudo dlv attach 44839
	```