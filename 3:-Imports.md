Since Bausslang is a module based language then instead of including header files you simply import the modules you want to use symbols from.

If no specific symbols are specified then all public symbols will be usable.

```
import MODULE;
import MODULE : MEMBERS;
```

Example:

```
import std.stdio;
import std.stdio : writeln;
import std.stdio : writeln readln; // Members are separated by white-spaces.
```