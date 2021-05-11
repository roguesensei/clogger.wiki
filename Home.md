# Welcome to the clogger wiki!
The purpose of this wiki is to outline the setup and basic usage of the `clogger` library (Pronounced "C Logger"). Please visit [rs-clogger.readthedocs.io](https://rs-clogger.readthedocs.io/) for the detailed API refence.
# What is it?
`clogger` is a tiny logging library written in C which I use in my own C/C++ projects. It's designed to be small and integratable into your own projects where you can easily abstract the functions should you choose to do so. It does however come with it's own builtin functions and customizable data structure, as well as a suite of assertion functions.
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