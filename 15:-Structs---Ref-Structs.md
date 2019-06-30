There are two types of structs in Royal. Regular structs known from C that are just plain data and then **ref struct**s which are similar to classes from other languages.

They're different though and can be both value and reference types (despite the **ref** in their type name.)

## Structs

A struct in Royal is different from structs in other languages in that it can actually have inheritance and supports interfaces.

A plain old struct will always be a value type and inheritance doesn't work like **ref struct** inheritance in that it just copies the members from its inheritance into itself.

There is no base-struct type available as a member etc. which means you cannot cast it to its base-struct.

```d
struct NAME
{
    ...
}

struct NAME : INHERITANCE
{
    ...
}
```

Example:

```d
struct PacketHeader
{
    ushort size;
    ushort id;
}

struct MessagePacket : PacketHeader
{
    uint messageSize;
    string message;
}

...

var const s = "Hello World"!;

var MessagePacket message;
message.size = (2 + 2 + 4 + s.length);
message.id = 1001;
message.messageSize = s.length:uint;
message.message = s;
```

Structs in Royal can be implicitly converted to byte arrays and byte arrays can implicitly be converted to structs.

Example:

```d
var const s = "Hello World"!;

var MessagePacket message;
message.size = (2 + 2 + 4 + s.length);
message.id = 1001;
message.messageSize = s.length:uint;
message.message = s;


var byte[]:const buffer = message;

message = buffer;
```

## Ref Structs

A **ref struct** ...