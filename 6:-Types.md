Bausslang is a statically typed language and below is a table of the standard types within the language.

Untyped integers/floating points will automatically be assumed to be either a float, double, int or long depending on its given value.

| Type | C-Type | Description | Val / MinVal / Range | MaxVal / Precision | Notes |
|---|---|---|---|---|---|
| bool | unsigned char | A boolean value | true / false | N/A |  |
| byte | unsigned char | An unsigned 8 bit integer | 0 | 255 |  |
| ushort | unsigned short | An unsigned 16 bit integer | 0 | 65535 |  |
| uint | unsigned int | An unsigned 32 bit integer | 0 | 4294,967295 |  |
| ulong | unsigned long long / unsigned long int / uint64_t | An unsigned 64 bit integer | 0 | 18446744073709551615 |  |
| ucent | N/A | An unsigned 128 bit integer | 0 | 340282366920938463463374607431768211455 | Not implemented yet |
| sbyte | char | A signed 8 bit integer | -128 | 127 |  |
| short | short | A signed 16 bit integer | -32768 | 32767 |  |
| int | int | A signed 32 bit integer | -2147483648 | 2147483647 |  |
| long | long long / long int / int64_t | A signed 64 bit integer | -9223372036854775808 | 9223372036854775807 |  |
| cent | N/A | A signed 128 bit integer | -170141183460469231731687303715884105728 | 170141183460469231731687303715884105727 | Not implemented yet |
| float | float | A 32 bit floating point | ±1.5 x 10−45 to ±3.4 x 1038 | ~6-9 digits |  |
| double | double | A 64 bit floating point | 	±5.0 × 10−324 to ±1.7 × 10308 | ~15-17 digits |  |
| decimal | N/A | A 128 bit floating point | ±1.0 x 10-28 to ±7.9228 x 1028 | 28-29 digits |  |
| real | long double | The largest native floating point available (At least 10 bytes, usually 12 or 16) | ? | ? |  |
| void | void | A void type |  |  |  |
| ptr | void* | An untyped pointer type |  |  |  |
| ptr:T | T* | A typed pointer |  |  |  |
| char | unsigned short | UTF-16 character |  |  |  |
| schar | char | A signed ASCII character |  |  | Should generally be avoided. Only exists for C compatibility. |
| string (alias) | N/A | A string type is not a real type in Bausslang and simply an alias to an array of immutable characters. |  |  | Alias for: char:immutable[] - UTF-16 |
| size_t | unsigned int / unsigned long long / unsigned long int / uint64_t | An unsigned integer that will be 32 bits when compiling to x86 or 64 bits when compiling to x64 | uint.max / ulong.max |  |  |
| ptrdiff_t | int / long long / long int / int64_t | A signed integer that will be 32 bits when compiling to x86 or 64 bits when compiling to x64 | int.max / long.max |  |  |
| struct | struct | A data structure type. |  |  |  |
| ref struct | N/A | A reference data structure type. |  |  | This is similar to classes in other languages. |
| object | N/A | The default base data type for all **ref structs** |  |  |  |

## Casting

Casting between types is done using the **:** symbol after the variable you want to cast.

You cannot cast mutability. Mutability will be inherited from the original value unless the left-hand operand specifies another valid mutability.

Ex. if the left-hand operand is a mutable reference type but it's set to an immutable reference type then a compiler error will be raised.

```d
VAR:TYPE_TO_CAST_TO
```

Example:

```d
var signedInteger1 = 100;
var signedInteger2 = 200;
var unsignedInteger3 = (signedInteger1:uint + signedInteger2:uint);

var mutableReference @= Child; // D equivalent: auto mutableReference = new Child;

// The casts below are implicit but shown to make the example clear.
var Parent mutableReference2 = mutableReference:Parent; // Ok.
var Parent:const constReference = mutableReference:Parent; // Ok.
var Parent:immutable immutableReference1 = constReference:Parent; // Not ok.
var Parent:immutable immutableReference2 = mutableReference:Parent; // Not ok.
var Parent mutableReference3 = constReference :Parent; // Not ok.
```

## String Encoding

By default all strings in memory will be assumed to be UTF-16.

Certain functions will allow this to be changed if another encoding is specified.

Example:

```d
var utf_16_string = "Hello World!";
write("textfile.txt", utf_16_string, string.encoding.utf8);
```

Strings are not compared by reference in Bausslang by default which means the **==** operators can be used to compare strings properly. This goes for any type of arrays.

To compare references by strings / arrays simply compare the pointers.

Example:

```d
var s1 = "Message1";
var s2 = "Message2";
var s3 = s1;
var s4 = s1.dup;

var r1 = s1 == s2; // false
var r2 = s1 != s2; // true
var r3 = s1.ptr == s3.ptr; // true
var r4 = s1.ptr != s2.ptr; // false
var r5 = s1 == s4; // true
var r6 = s1.ptr == s4.ptr; // false
```

## Arrays

Arrays are specified using the **[** and **]** symbols.

Example:

```d
var a = [1,2,3]; // Whether it's static or dynamic depends on how the content is used.
var int[] b; // dynamic
var int[2] c; // static

var value = a.get(1);
a.set(1, 2);

a.push(3);
a ~= 3; // Same as a.push(3);
```

### Slices

A slice is basically a sub array. It's basically a new array that is referring to a subset of the array it's a slice of.

This means that if you change the slice then you'll also change the original array.

You can create slices of both static and dynamic arrays.

```
var a = [1,2,3,4,5];

var b = a.slice(1, 3);

b.set(0, 3);

writeln(a);
writeln(b);
```

Prints:

```
[1,3,3,4,5]
[3,3]
```

## Associative Arrays / Maps / Hash Maps

Associative arrays are specified similar to arrays but by defining two types using the **:** symbol.

The first type is the key, the second type is the value.

Example:

```d
var int:string[] map1;

map1.add(1, "Hello 1!");
map1.add(2, "Hello 2!");

var int:string[] map2 = [1:"Hello 1!", 2:"Hello 2!"];
var map3 = [1:"Hello 1!",2:"Hello 2!"];
var int:string[5] map4; // Capacity of 5.

var message = map1.get(2);

map1.clear();
```