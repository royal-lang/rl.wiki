Bausslang is a statically typed language and below is a table of the standard types within the language.

Untyped integers/floating points will automatically be assumed to be either a float, double, int or long depending on its given value.

| Type | C-Type | Description | Val / MinVal | MaxVal | Notes |
|---|---|---|---|---|---|
| bool | unsigned char | A boolean value | true / false | N/A |  |
| byte | unsigned char | An unsigned byte | 0 | 255 |  |
| ushort | unsigned short |  |  |  |  |
| uint | unsigned int |  |  |  |  |
| ulong | unsigned long long / unsigned long int / uint64_t |  |  |  |  |
| ucent | N/A |  |  |  |  |
| sbyte | char |  |  |  |  |
| short | short |  |  |  |  |
| int | int |  |  |  |  |
| long | long long / long int / int64_t |  |  |  |  |
| cent | N/A |  |  |  |  |
| float | float |  |  |  |  |
| double | double |  |  |  |  |
| decimal | N/A |  |  |  |  |
| real | long double |  |  |  |  |
| void | void |  |  |  |  |
| ptr | void* |  |  |  |  |
| ptr:T | T* |  |  |  |  |
| char | unsigned char / unsigned short / unsigned int |  |  |  |  |
| schar | char |  |  |  |  |
| string (alias) | N/A |  |  |  | Alias for: char:immutable[] |
| size_t | unsigned int / unsigned long long / unsigned long int / uint64_t |  |  |  |  |
| ptrdiff_t | int / long long / long int / int64_t |  |  |  |  |
| struct | struct |  |  |  |  |
| ref struct | N/A |  |  |  |  |
| object | N/A |  |  |  |  |