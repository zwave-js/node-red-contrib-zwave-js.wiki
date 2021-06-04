## Node Red Standard Install.
Installing into Node Red, is achieved via the palette menu.  

If your Node Red Instance is running under a PM2 deamon, and that deamon is run under `root`, for some reason, the `npm` process does not get access to the root home directory, which is needed to compile some native libs for the `serialport` package.  

If you are experiencing this issue, use the Command Prompt install method, where you can execute `npm` with sudo