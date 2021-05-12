clogger also provides functions for logging to a file.
```c
// Will return a `CLOGGER_TRUE` or `CLOGGER_FALSE`
clog_append_to_file("log.txt", __FUNCTION__, "Egg zample");
```
There is also the option of prepending to a log file and string formatting is supported.
```c
const char* greeting = "Hello there";

clog_prepend_to_file("log.txt", NULL, "General Kenobi");
clog_prepend_to_file("log.txt", NULL, "%s", greeting);
```