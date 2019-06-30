Bausslang does not use header files similar to C/C++. It uses module based compilation.

All **.bl** files must include a module statement at the top of the file which sets the identifier of the module.

```d
module IDENTIFIER;
```

Example:

```d
module main;
```