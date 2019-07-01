Traits are similar to interfaces but are not types that are inherited.

A trait is used to share functionality between types that do not have inheritance etc.

They're also useful for types you do not control yourself but want to share functionality with.

A general naming convention for traits is to always have **Trait** as part of their name.

```d
trait NAME
{
}
```

Example:

```d
trait BazTrait
{
    fn baz();
}
```

```d
ref struct Foo
{
    fn baz() { ... }
}

ref struct Bar
{
    fn baz() { ... }
}

ref struct Boo
{
    fn boo() { ... }
}
```

```d
fn callBaz(BazTrait bazTrait)
{
    bazTrait.baz();
}
```

```d
var foo @= Foo;
var bar @= Bar;
var boo @= Boo;

callBaz(foo); // Ok.
callBaz(bar); // Ok.
callBaz(boo); // Error: The type 'Boo' does not satisfy the trait 'BazTrait'
```