## Types
### Basic Types
+ `i32` 32-bit signed integer
+ `c8` 8-bit ascii char

Because of v0.01, the number of basic types is limited to a minimized 2.

### User-defined types

We will use some denotation to formalize expression of syntaxes:
1) `[something]` means this syntax component specified by `something` is optional and can be omitted.
2) `<something>` means there is not literally a `"<something>"` but a component that should be replaced with
the syntax component specified by `something`.
3) `[something]...` means this component should be repeated zero or arbitrary times.
4) `<something>...` means this component should be repeated one or arbitrary times. If there is a comma to split the components, the last comma is not allowed. 

+ struct-name declaration
```
struct [struct-name]
{
    [ <type-specifier> <field-name> [: expression]; ]...
};
```
`[struct-name]` is the name of the declared `struct`;
`<type-specifier>` is the specifier of the field `field-name`. It can be any of the basic types or names of the user defined type.
The structure ```struct [struct-name] { [ <type-specifier> <field-name>; ]... }``` itself, is also a type-specifier, thus we can declare the type inline with the name.
`[: expression]` defines the initial value once the `struct-name` is created, which will be discussed latter.


example:
+ basic
```
struct Dummy
{
    i32 x;
    i32 y;
};
```
+ with another user-defined struct-name
```
struct Xiaoyuege
{
    Dummy dummy;
    i32 x;
};
```
+ declaring the type inline
```
struct Pangpangjie
{
    struct {
        i32 play;
        i32 sleep;
    } behaviors;
    i32 year_or_birth;
};
```

+ generic struct-name declaration

generic struct-name declaration enables us to reuse the declaration with different type filling into placeholders.
It is similar to C++ template, but we first want to define a simpler version.

```
struct [struct-name] < <struct-generic-parameter>... >
{
    [ <type-specifier> <field-name> [: expression]; ]...
};
```
`<struct-generic-parameter>` is composed of `(type|<type-specifier>) T,`, where `type` is a keyword itself, `T` is the name of the parameter.
With the struct-generic-parameters : `< <struct-generic-parameter>... >`, we create a scope inside `{...}`, where names declared here can be used. If `T` follows `type`, it is a placeholder for arbitrary `<type-specifier>`. If `T` is follows `<type-specifier>`, it will replace values. 
```
struct Pair<type T1, type T2>
{ 
	T1 first;
	T2 second;
};
Pair<i32, i32> pair1;

struct { i32 first; i32 second; } pair2; 
/* pair1 and pair 2 are exactly of the same structure. */
Pair<c8, i32> pair3;
```

+ function declaration
```
([parameter-declaration]...) -> <type-specifier> <function-name> : <expression>;
```
`[parameter-declaration]...` is a comma separated list of parameter declaration, which is
`<type-specifier> <parameter-name>`; This creates a scope in `<expression>` where names in `<expression>` will be binded with these values.

For example:
```
(i32 second) -> i32 AddOneSecond : second + 1; 
i32 origin : 1;
i32 new : AddOneSecond(origin); // new = 2
```

+ generic function declaration

Similar to generic struct declaration, we can create function with generic types.
```
([parameter-declaration]...) -> <type-specifier> <function-name> <struct-generic-parameter>... : <expression>;
```
Since we used the same description `<struct-generic-parameter>`, the usage of generic function declaration is the same as generic struct declaration. If `<function-name>` is called with `<function-name>(...)`, we will map the types in the arguments with `([parameter-declaration]...)`. The rules will be specified latter. **TODO**
```
(T a, T b, T c) -> T threeSum <type T>: a + b + c;
i32 result : threeSum(1, 2, 3); 
/* Same here as we declare that `(i32 a, i32 b, i32 c) -> i32 threeSum : a + b + c;` */
Magic m1 : Magic(1), m2 : Magic(2), m3 : Magic(3); /* Assume that operator '+' between Magic is declared. */
Magic result : threeSum(m1, m2, m3);
```