Just like Royal has compile-time conditionals and it also supports compile-time loops.

All type of loops like **for**,**foreach** and **while** have static versions.

A static loop can be executed anywhere and not just in code and can be used to dynamically create multiple variables etc.

Static loops do not create scopes BUT any compile-time constants like **enum** created within their scope will be unique per iteration and thus there is a **compile-time scope**.

```d
static for (PRE_INITIALIZATION, CONDITION, POST_EXPRESSION) // Or just: static for PRE_INITIALIZATION, CONDITION, POST_EXPRESSION
{
    ...
}
```

```d
static foreach (VALUE, ITERATABLE_ELEMENTS) // ITERATABLE_ELEMENTS are ex. arrays, ranges etc. Or just: foreach VALUE, ITERATABLE_ELEMENTS
{
    ...
}

static foreach (INDEX, FROM .. TO) // FROM and TO must be integers.
{
    ...
}

static foreach (KEY,VALUE, ITERABLE_ELEMENTS) // ITERABLE_ELEMENTS are ex. arrays, associative arrays etc.
{
    ...
}
```

```d
static while (CONDITION) // Or just: static while CONDITION
{
    ...
}

static do
{
    ...
} static while (CONDITION);
```

Examples:

```d
enum names = ["x", "y", "z"];

struct Point3d
{
    static foreach (name, names)
    {
        enum varName = "var int " ~ name ~ ";";

        mixin(varName);
    }
}
```

Result:

```d
struct Point3d
{
    var int x;
    var int y;
    var int z;
}
```