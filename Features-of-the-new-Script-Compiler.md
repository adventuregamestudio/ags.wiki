# Note, this is work in progress. I'm currently actively working on it. It will change fast.

#  Extensions to the type system

## Structs

`Struct`s can contain variables that are other `struct`s In this case, `managed struct`s can only be included via pointers; non-managed structs may **not** be included via pointers.

```
struct Pair { 
    int X, Y; 
};
managed struct Trio {
    int X, Y, Z; 
};

struct TalkingPositions { 
    Pair PosOfChar1, PosOfChar2; // these components can't be Pair * because Pair isn't managed
}; 
struct FloatingHead { 
    Trio *  HeadPos;     // HeadPos must be pointer because Trio is managed;
};
```

__Note__: Currently there is an engine limitation that prevents managed structs from containing other managed structs or arrays. 


Immediately after a `struct` definition, you can define global variables that have the type of the struct:

```
managed struct Pair
{
    int i, j;
} * pair1;
```

## Functions
Functions can now be defined in any sequence. So you can reference a function first and define it afterwards. This makes recursive algorithms much easier to code.

```
int  Func1(int a)
{
    return 2 * Func2(a);    // uses Func2()
}

int Func2(int a)     // defines Func2() and is below its first use -- this used to be illegal.
{ … }
```

You can declare the signature of a function by having a ';' follow the function header instead of the body. This is called a “forward declaration” of the function.
There are two variants of forward declarations: 
- Forward declarations of functions that are outside a `struct` declaration
- Forward declarations of functions that are within a `struct` declaration.

Rules for forward declarations:
- Parameters needn't be named `int a(int, float);`
- If you do name the parameters in forward declarations, the names are immaterial. `int a(int b, float c);`
- You can have any number of forward declarations as long as they are compatible with each other and with the function declaration where the body follows (see below). Each function may only be defined once with body.
- Forward declarations need to have the `import` keyword only when the function is imported or generally, when it needs to be available in other modules. 
    - This means specifically, if the forward declaration is in a header file then it should have the `import` modifier.
    - If you have a `struct` declaration in a code file (.asc file) and if that `struct` has functions then it makes sense to declare the function headers without the `import` keyword. The `struct` is only going to be used within the module, so its functions will also only be used within the module. (Say what you mean)


