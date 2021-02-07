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