## Usage
  
The command to enable logging is

`@useLog("log-file-name")`

The log will contain various details about what femshop is doing, the generated code, and timing numbers for several parts of the process.

To dump the current configuration or problem info to the log use
```
log_dump_config();
log_dump_prob();
```
It's important to end the script with 

`@finalize()`

Which finishes, cleans up and closes the log as well as any generated files.