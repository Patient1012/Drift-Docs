# Switch Statements


Switch statements have a more minimal syntax than C, removing case keyword, this brings them closer to switch statements in Zig.
```
i32 func2() {
    i32 num = 5;
    i32 num2 = 10
    switch(num) {
        1 -> return num;
        2 -> return num - num2;
        3,4,5 -> return num + num2;
        else -> return 1;
    }
}

char character = 'b';

switch(character) {
    'a' -> return 'a';
    else -> return 'b';
}
```
