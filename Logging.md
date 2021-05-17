## Usage
  
The command to enable logging is

`@useLog("log-file-name")`

The log will contain various details about what femshop is doing, the generated code, and timing numbers for several parts of the process.

The amount of info in the log, verbosity, is set by calling `set_log_level(n)` where n is 0, 1, 2, or 3.

* 0 = minimal, not very useful
* 1 = basic messages about steps to show progress
* 2 = default, some details about each step
* 3 = debug, lots of info for debugging, may be hard to read

To dump the current configuration or problem info to the log use
```
log_dump_config();
log_dump_prob();
```
It's important to end the script with 

`@finalize()`

Which finishes, cleans up and closes the log as well as any generated files.