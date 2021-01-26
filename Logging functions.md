# Logging functions
Alongside the `clog_message` function is a family of functions for the standard logging levels. These functions, in addition to the standard log message, include the log level within the log message.

![Log Level Colours](res/log_level_colours.png)

Furthermore, `clog_info()` and `clog_debug()` will not log to the console by default (See [Debug Mode](https://github.com/RogueSensei/clogger/wiki/Debug-Mode)).
|Function|Logging Level|Debug only|
|:-|:-|:-|
|`clog_message`|N/A|No|
|`clog_info`|INFO|Yes|
|`clog_debug`|DEBUG|Yes|
|`clog_warning`|WARNING|No|
|`clog_error`|ERROR|No|
|`clog_fatal`|FATAL|No|