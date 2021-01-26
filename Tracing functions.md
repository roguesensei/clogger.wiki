# Tracing functions
You can log a function trace to make debugging easier with the `clog_trace` function.
```c
clog_trace(__FUNCTION__, __FILE__, __LINE__);
```
This will display the traceback in a readable format.

![img.png](res/traceback.png)

In my case, my IDE makes that link clickable and will take me straight to the line the trace was called on. The most common tracebacks will likely be the line it was called on, so you can use the shorthand macros `CLOGGER_TRACE()` or `CLOGGER_TRACE_LINE()` if you want to specify a line.
```c
CLOGGER_TRACE();
CLOGGER_TRACE_LINE(5);
```