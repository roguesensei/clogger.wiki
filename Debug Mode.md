# Debug mode
In debug mode, `clog_info()` and `clog_debug()` log messages will be logged to the console; this is turned off by default to improve performance. To turn it on you can either:
1. Include a definition for the `CLOGGER_DEBUG` macro
```cmake
if (MY_DEBUG_CONFIG)
    # Preferred
    target_compile_definitions(clogger PUBLIC -DCLOGGER_DEBUG)
endif ()
```
```cmake
if (MY_DEBUG_CONFIG)
    # Dirty but worky
    add_definitions(-DCLOGGER_DEBUG)
endif ()
```
2. Use the builtin `set_clogger_debug()` function
```c
void my_debug_function()
{
    set_clogger_debug(CLogTrue); // or CLOGGER_TRUE
    
    char* message = "Debug mode is turned on";
    clog_info("DEBUG FUNCTION", "%s", message);
}
```