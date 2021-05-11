You can make assertions with clogger, where it will print a custom formatted message and call the stdlib `abort()` function should the supplied condition fail.
```c
int main()
{
    int x = 0;
    int y = 1;

    clog_assert(x == y, __FUNCTION__, "x is not y; received values: x = %d y = %d", x, y);

    return 0;
}
```
![img.png](res/assert.png)

There are also a wide varitety of assert functions for specific cases such as assessing equality of checking if a pointer is `NULL`:
```c
int main()
{
    int x = 0;
    int y = 1;

    clog_assert_int32_eq(x, y, __FUNCTION__, "x should equal y");
}
```
These functions will include more detail about the expected vs actual results.

![img.png](res/assert_int32_eq.png)
### Non-fatal assertions
If you want to make assertions that don't abort on failure, you can use the `expect` family of functions, replacing the word `assert` with `expect`:
```c
int main()
{
    int x = 0;
    int y = 1;

validate:

    if (!clog_expect(x == y, __FUNCTION__, "x should equal y"))
    {
        // Handle failed assert
        x = 1;

        clog_info(__FUNCTION__, "Handled");
        goto validate; // I promise this is for the example only
    }

    clog_info(__FUNCTION__, "x is y");

    return 0;
}
```
Notice how the `expect` function can be used in an `if` statement. This is because the `expect` family functions return the result of the assert as oppose to aborting, giving the programmer the opportunity to handle any failed assertions.

For the full list of `assert` and `expect` functions, see the [API Reference](https://rs-clogger.readthedocs.io/en/latest/clog__assert_8h.html#a34138aa6d3fa6c863d5226414a7e9bf9)