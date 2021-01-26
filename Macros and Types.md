# Macros and Types
|Macro|Value|Description|
|:-|:-|:---|
|`CLOGGER_FALSE`|0|`CLoggerBool` representation of `false`|
|`CLOGGER_TRUE`|1|`CLoggerBool` representation of `true`|
|`CLOG_DEBUG_DEFAULT`|`CLOGGER_TRUE`/`CLOGGER_FALSE`|Determines default Debug "mode" based on whether or not `CLOGGER_DEBUG` is defined (See [Debug Mode](https://github.com/RogueSensei/clogger/wiki/Debug-Mode))|
|`CLOGGER_API`|`extern "C"`/Nothing|Used for C++ backwards compatability|
### CLoggerBool
The `enum CLoggerBool` has values:
- `CLogFalse = CLOGGER_FALSE`
- `CLogTrue = CLOGGER_TRUE`
The `typedef` shorthand is `clog_bool`
## Did I mention the pretty colours?
You can make use of the macros in `ansi.h` to apply your own colours.
```c
clog_debug(__PRETTY_FUNCTION__, CLOGGER_BG_HMAG"%s", "Pretty colours");
printf(CLOGGER_FG_BOLD_WHT"Using std printf");
```
![img.png](res/pretty_colours.png)