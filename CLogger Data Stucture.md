# `clogger_t` Data Structure
The `clogger_t` data structure allows the programmer to congifure a more advanced logging suite, including settings for:
- Names (for areas, for example)
- Log levels
- Error callback functions
### Basic Usage
The recommended way to initalize a `clogger_t` struct is with the `make_clogger()` function, which takes a name as a parameter and returns a `clogger_t` struct.
```c
clogger_t clogger = make_clogger("App");
```
This will intialze a ready-to-go logger with the default log level set to `CLOG_LEVEL_WARNING`. To log using these settings, use the `clogger_log` function family, which works just like the `clog_log` functions, but takes a pointer to this data structure as the first parameter.
#### Sample
```c
#include <clogger.h>

int main()
{
    clogger_t clogger = make_clogger("App");
    clogger.log_level = CLOG_LEVEL_INFO; // Setting the log level to CLOG_LEVEL_INFO

    // Second heap allocated logger
    clogger_t* renderer_logger = malloc(sizeof(clogger_t));
    *renderer_logger = make_clogger("Renderer");

    // Using the clogger_log function family
    clogger_info(&clogger, __FUNCTION__, "Hello, %s!", clogger.name);
    clogger_warning(renderer_logger, NULL, "Renderer was allocated on the heap, remember to clean up");

    free(renderer_logger);

    return 0;
}
```
![Log Level Colours](res/clogger_t.png)
### Setting Message Level
By default, the `make_clogger` functions sets the log level to `CLOG_LEVEL_WARNING`. You can change this yourself, for example via a macro for debug builds:
```c
int main()
{
    clogger_t clogger = make_clogger("App");

#ifdef DEBUG
    clogger.log_level = CLOG_LEVEL_DEBUG;
#endif

    clogger_debug(&clogger, __FUNCTION__, "Debug enabled");
    clogger_error(&clogger, __FUNCTION__, "Errors will still show");

    return 0;
}
```
In this example, should a release build be compiled, where the `DEBUG` macro is not defined, the debug message will not show, but the error message will. Naturally, if the `DEBUG` macro is defined, both messages will show.
### Error callback
If the clogger_error/clogger_critical functions are called, there is an opportunity to assign a callback function in the event these happen. The callback function should have a `void` signature, with parameters `(clog_level_t level, const char* clogger_name, const char* location)` like the example below:
```c
void panic(clog_level_t level, const char* clogger_name, const char* location)
{
    printf("Keep calm and carry on\n");
}

int main()
{
    clogger_t clogger = make_clogger("App");
    clogger.error_callback = panic;

    clogger_error(&clogger, __FUNCTION__, "Something went wrong");

    return 0;
}
```