Contracts are useful for contract creation on types and function. These can help debugging and also making sure values, types etc. satisfies the given type or function's contract.

## Invariants (Type Contracts)

Contracts for types like **struct**s are called invariants. The type's invariant can be used to validate that members of the type satisfied the contract of the type. The invariant is called every time a property of the type is set.

```d
struct NAME // Or: ref struct NAME
{
    invariant
    {
        ASSERTS
    }
}
```

Example:

```d
ref struct Date
{
    prop int day { get; set; }
    prop int hour { get; set; }

    invariant
    {
        assert(day >= 1 && day <= 31);
        assert(hour >= 0 && hour < 24);
    }
}
```

## Contracts (Function Contracts)

Function contracts are created using nested functions with special names.

For the **in** contract simply create a function like **fn __in();** and for **return / out** contracts create a function like **fn __return(returnValue);**

```d
fn NAME()
{
    fn __in()
    {
        ASSERTS
    }

    fn __return()
    {
        ASSERTS
    }
}
```

Example:

```d
fn int div(int x, int y)
{
    fn __in()
    {
        assert(x != 0 && y != 0);
    }

    fn __return(int returnValue)
    {
        assert(returnValue > 0);
    }

    return x / y;
}
```

```d
var result = div(10, 10); // Ok.

...

var result = div(10, 20); // Assert error from fn __return();

...

var result = div(0, 5); // Assert error from fn __in();
```