# Dynamic Arrays

Arrays can also be dynamically sized using !:

```
i32 ages[!] = {5,10,20};

str names[!];
```

Dynamic arrays work exactly like normal arrays, they can be accessed and inedexed normally.

However, there is a performance cost as normal statically sized arrays are allocated on the stack,
whereas dynamic array are on the heap at runtime.
