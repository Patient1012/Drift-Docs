# The heap

## Primitive Heap Allocation

To allocate a primitive time on the heap (and therefore at runtime) use the syntax bellow:
```
i32! value = 10;
char! letter = 'a';
str! name = "bob";

i32!? anothervalue = null; // a 32 bit integer which can be null allocated on the heap
```


## Type Allocation on Heap

To allocate a fixed array on the heap:
```
i32![20] arrayname;
arrayname[12] = 100;
// ok, within the array
arrayname[22] = 200;
// will give an error, accessed outside the array
```
