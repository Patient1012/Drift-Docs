# null

Nullability is not automatically supported by normal primitive types. However, it can be added with the suffix ? for example:
```
 
i32? nameval = null;

if (name == "bob") {
    nameval = 1;
}
```

Nullability can be checked using a if statement:
```
i32? foo = null;

if (foo == null) {
    println("foo is null");
} else {
    println("foo is not null");
}

