Bausslang is able to directly call C headers by including header files with the **include** keyword. To use a function specified in a header file its signature must be specified using the **internal** keyword prior to the function definition.

To include a header file simply create an include statement within the module's scope.

```d
include HEADERFILE;
```

The header file value must be a string.

Example:

```d
include "stdio.h";
```

To define a function from a header file simply use the **internal** keyword to specify the function signature.

This is superior to just allowing directly usage of the functions because restrictions can be put onto the definition etc. which can ensure safety of otherwise unsafe functions.

```d
internal BAUSSLANG_FUNCTION_DEFINITION;
```

Example:

```d
internal fn printf(string message);
```