Delve requires Go 1.5 or greater to build and expects `GO15VENDOREXPERIMENT` to be set properly (see: [Go 1.5 Vendor Experiment](https://docs.google.com/document/d/1Bz5-UB7g2uPBdOx-rw5t9MxJwkfpx90cqG9AFL0JAYo/)).

#### Linux

##### 1) Make and install the `dlv` binary
```
$ GO15VENDOREXPERIMENT=1 make install
```

You're done! If that didn't seem to work correctly, the following works to retrieve dependencies and install to $GOPATH/bin

```
go get -v -u github.com/peterh/liner github.com/derekparker/delve/cmd/dlv
```


#### OS X

##### 1) Create the Cert

You must create a self signed certificate and sign the binary with it:

* Open application “Keychain Access” (/Applications/Utilities/Keychain Access.app)
* Open menu /Keychain Access/Certificate Assistant/Create a Certificate...
* Choose a name (dlv-cert in the example), set “Identity Type” to “Self Signed Root”, set “Certificate Type” to “Code Signing” and select the “Let me override defaults”. Click “Continue”. You might want to extend the predefined 365 days period to 3650 days.
* Click several times on “Continue” until you get to the “Specify a Location For The Certificate” screen, then set “Keychain to System”.
* If you can't store the certificate in the “System” keychain, create it in the “login” keychain, then export it. You can then import it into the “System” keychain.
* In keychains select “System”, and you should find your new certificate. Use the context menu for the certificate, select “Get Info”, open the “Trust” item, and set “Code Signing” to “Always Trust”.
* [At least on Yosemite:] In keychains select category Keys -> dlv-cert -> right click -> GetInfo -> Access Control -> select "Allow all applications to access this item" -> Save Changes.
* You must quit “Keychain Access” application in order to use the certificate and restart “taskgated” service by killing the current running “taskgated” process. Alternatively you can restart your computer.
* Clone this project: git clone git@github.com:derekparker/delve.git && cd delve
* Run the following: `GO15VENDOREXPERIMENT=1 CERT=dlv-cert make install`, which will install the binary and codesign it.

All `make` commands assume a CERT environment variables that contains the name of the cert you created above.
Following that you can `CERT=dlv-cert make install` which should install the binary and codesign it. For running tests, simply run `GO15VENDOREXPERIMENT=1 CERT=dlv-cert make test`.

##### 2) Install the binary

Provide the `GO15VENDOREXPERIMENT` and `CERT` env vars and type `make install`. The `GO15VENDOREXPERIMENT` env var simply opts into the [Go 1.5 Vendor Experiment](https://docs.google.com/document/d/1Bz5-UB7g2uPBdOx-rw5t9MxJwkfpx90cqG9AFL0JAYo/).
```
$ GO15VENDOREXPERIMENT=1 CERT=mycert make install
```
The Makefile also assumes that `GOPATH` is single-valued, not colon-separated.

The makefile is only necessary to help facilitate the process of building and codesigning.

#### Windows

If you have a unix-y shell on Windows ([MSYS2](http://sourceforge.net/p/msys2/wiki/MSYS2%20installation/), [CYGWIN](https://cygwin.com/install.html) or other), follow the Linux installation directions above.  

From a standard Windows `cmd` shell, use the following steps:
##### 1) Install MinGW

Install [MinGW-W64](http://sourceforge.net/projects/mingw-w64/) to get a GCC toolchain which is required to [build with CGO on Windows](https://github.com/golang/go/wiki/cgo#windows).

You should select:

* Version: Latest available (`5.3.0` at time of writing)
* Architecture: `x86_64`
* Threads: `posix` (shouldn't actually matter)
* Exception: `seh` (shouldn't actually matter)
* Build revision: Latest available (`0` at time of writing)


##### 2) Make and install the `dlv` binary
```
$ set GO15VENDOREXPERIMENT=1 
$ mingw32-make install
```

You're done!