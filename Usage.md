The debugger can be launched in three ways:

* Compile, run, and attach in one step:

	```
	$ dlv debug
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
	$ dlv exec path/to/program
	```

* Provide the pid of a currently running process, and the debugger will attach and begin the session.

	```
	$ sudo dlv attach 44839
	```

### Passing arguments

Delve will pass any arguments after `dlv debug|test|trace` to the newly created process. In order to pass flags to the new process use `--` followed by the flags.

#### Examples

    $ dlv debug -- -http=:6060
  
    $ dlv debug arg1 -- -flag1 -flag2

    $ dlv test -- -test.run TestName
