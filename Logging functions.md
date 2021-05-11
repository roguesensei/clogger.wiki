Alongside the `clog_message` function is a family of functions for the standard logging levels. These functions, in addition to the standard log message, include the log level within the log message.

![Log Level Colours](res/log_level_colours.png)

The function log levels are as follows, based on the `clog_level_t` enumeration.
|Function|Logging Level|
|:-|:-|
|`clog_message`|CLOG_LEVEL_MESSAGE|
|`clog_info`|CLOG_LEVEL_INFO|
|`clog_debug`|CLOG_LEVEL_DEBUG|
|`clog_warning`|CLOG_LEVEL_WARNING|
|`clog_error`|CLOG_LEVEL_ERROR|
|`clog_critical`|CLOG_LEVEL_CRITICAL|