# Logging to file
```c
// Will return a clogger_bool
clog_bool success = clog_to_file("log.txt", __FUNCTION__, "Egg zample");
```
Currently `clog_to_file` is the only function that doesn't support string formatting.