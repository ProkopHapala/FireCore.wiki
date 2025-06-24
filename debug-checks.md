## Asserts

* Normally in C++ there is this `assert(condition)` from `<cassert>`
```C++
#include <cassert>; 
assert(!std::isnan(value) && !std::isinf(value) && value >= 0.0);
```
* This assert is compiled only in DEBUG mode, in optimized code as no runtime cost.
* [see mistral](https://chat.mistral.ai/chat/0350844f-a221-4c6a-b452-289b7eaa8c17)

However we want to make our own which provides a bit more information - i.e. it can execute code prividing more detailed output. We did it [here](https://github.com/ProkopHapala/FireCore/commit/25c61ae6657866546380eed348c2260d14515eb0):

```C++
#ifdef DEBUGBUILD
#define _assert( cond, action ) \
    if( !(cond) ){ \
        printf("Assertion failed: %s, line: %d  function: %s file: %s \n", #cond, __LINE__, __FUNCTION__, __FILE__ ); \
        printf("  => execute action: %s", #action ); \
        {action;} \
    }
#else
#define _assert( cond, action )
#endif
```

can be used like this:
`_assert(0>1, double a=2; printf("HELLO a(%g)+2= %g \n", a, a+2 ); exit(0); );`