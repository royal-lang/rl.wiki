Since Bausslang is a module based language then instead of including header files you simply import the modules you want to use symbols from.

If no specific symbols are specified then all public symbols will be usable.

```d
import MODULE;
import MODULE : MEMBERS;
```

Example:

```d
import std.stdio;
import std.stdio : writeln;
import std.stdio : writeln readln; // Members are separated by white-spaces.
```

Imports doesn't necessarily have to be specified within the global scope of a module. They can be specified locally to a scope within a function etc. which will localize symbols imported to the specific scope.

Ex.

```d
fn myFunction()
{
    import std.stdio;

    // std.stdio symbols are available here.
}

// std.stdio symbols are not available here.
```