# Welcome to the clogger wiki!
The purpose of this wiki is to outline the basic usage and the technical documentation of the `clogger` library. Please note, the library was only recently released and the documentation is still being written alongside it.
# What is it?
`clogger` is a tiny logging library written in C with planned extensions for C++. It's designed to be small and integratable into your own projects where you can easily abstract the functions should you choose to do so. It does however come with it's own builtin functions and easy debug mode toggle, so that's fewer macros for you to write.
# What isn't it?
Anything fancy. Just pure functions that do what they say on the tin.
# How do you use it?
1. Include the `clogger.h` header in your application
2. Start logging
### Example
```c
# include <clogger.h>

int main()
{
    // Usage: Takes const char* parameters "location" and "message"
    // "location" would typically be the function it was called on
    clog_message(__FUNCTION__, "Greetings, universe!");

    return 0;
}
```
Much like the good old fashioned `printf()` function, the `clog` console logging functions support string formatting.
### Example
```c
# include <clogger.h>

int main()
{
    const char* location_param = "I also support string formatting";
    int bits = 8;

    clog_message(location_param, "Mario looks good in %i-bit", bits);

    return 0;
}
```
The library handles logging in the format `timestamp >> location >> message`

![image](res/simple_out.png)