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
The structure ```struct [struct-name] { [ <type-specifier> <field-name> [: expression];  ]... }``` itself, is also a type-specifier, thus we can declare the type inline with the name.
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
Pair<i32, i32> pair1 : { 0, 0 };

struct { i32 first; i32 second; } pair2 : { 0, 0 };
/* pair1 and pair 2 are exactly of the same structure. */
Pair<c8, i32> pair3 : { 'a', 0 };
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
([parameter-declaration]...) -> <type-specifier> <function-name> [< <struct-generic-parameter>... >] : <expression>;
```
Since we used the same description `<struct-generic-parameter>`, the usage of generic function declaration is the same as generic struct declaration. If `<function-name>` is called with `<function-name>(...)`, we will map the types in the arguments with `([parameter-declaration]...)`. The rules will be specified later, which is expected to be discussed with _expression_. **TODO**
```
(T a, T b, T c) -> T threeSum <type T>: a + b + c;
i32 result : threeSum(1, 2, 3); 
/* Same here as we declare that `(i32 a, i32 b, i32 c) -> i32 threeSum : a + b + c;` */
Magic m1 : Magic(1), m2 : Magic(2), m3 : Magic(3); /* Assume that operator '+' between Magic is declared. */
Magic result : threeSum(m1, m2, m3);
```

## Declaration
In _krypton_, there are two types of declarations : _value declaration_ and _datatype declaration_.
A _value _can be in-memory values, which takes concrete memory in the RAM and may be referred to, like a 32-bit integer indicated by `i32`, an object of user-defined struct `A` or a function `(i32)->i32`. _value declaration_ create a _value_ at the same time we _evaluate_ the declaration. The initial value must be explicit. About _evaluation_, we will discuss later. **TODO**

### value declaration
```
<type-specifier> <entity_to_initializer COMMA>... ;
```
`<entity_to_initializer>` is a colon-separated pair of `name` and `initializer`.
```
<entity_to_initializer> -> 
   <name> : <initializer>
```
For a general look, there are some examples:
```
i32 a : 1; // Define a 32-bit integer value named a, with value 1;
i32 a : 1, b : 2, c : 3; // Define three 32-bit integer value named a, b, c, with value 1, 2, 3 respectively.
struct A { i32 a; i32 b; }; // Declare datatype, a user-defined type A;
A a : { 1, 1 }; // initializer_list style initializer. a.a = 1 && a.b = 1;
A b : { a : 2, b : 2 };  // kw_list style initializer. a.a = 2 && a.b = 2; The order of names can be arbitrary.
struct A<type T>
{
   T t;
}<i32> a : { 1 };  // Immediate-instantiation.
(i32 a) -> i32 AddOne : a + 1; // Declare a function of type (i32)->i32
/*
(i32 a) -> i32 AddOne : a + 1, AddTwo : a + 2; // One declaration can only declare one function. This is not allowed.
*/
(T a) -> T AddOneGeneric<type T> : AddOne(a); // Declare a template function. This is legal because there are maybe other overloads of AddOne()  
```

If you are familiar with BNF, the `->` operator's meaning above is clear for you. `->` means we may replace the component of the left hand side to the right hand side. If we put a newline after `->`, it gives the above meaning.

`name` specify the name of the declared value, `initializer` indicates its value. There are three types of initializer.

```
<initializer> ->
   <expression> |
   <kw_list> |
   <initializer_list>

<kw_list> ->
   { [<name> : <initializer>,]... }

<initializer_list> ->
   { [<initializer>,]... }
```

`<expression>` can be any value that is the same as `<type-specifier>`, especially a _constructor_.
`<kw_list>` binds each name to its associated initializer.
`<initializer_list>` binds each initializer to its corresponding name according to the order.

+ constructor
_constructor_ is a function that returns a `struct`, it is defined and called with special syntax.
```
struct A
{
    i32 i;
    i32 j;
    (i32 a) : A{ a, a + 1 }; // ctor is a special function that omits return type-specifier.
    (i32 a, i32 b) : A{ a, b }; // it can be overloaded.
    (i32 a, i32 b, i32 c) : A(a+1);
};
A a : A(1), b : A(2); // use ctor to initialize name a and name b.
```
It's syntax is as follow. It is noteworthy that generic constructor is also supported.
```
<constructor> ->
   ([parameter-declaration]...) : <struct-name> <initializer> ;

<constructor> ->
   ([parameter-declaration]...) [< <struct-generic-parameter>... >] : <struct-name> <initializer> ;
```

### datatype declaration

datatype declaration is already discussed in `struct-name declaration` and `generic struct-name declaration`, but in this section we will introduce more semantics, as mentioned above.

`struct-name declaration` can be seen as `generic struct-name declaration` with zero parameter. Their common syntax is:
```
struct [struct-name] [< <struct-generic-parameter>... >]
{
    [
        <type-specifier> <field-name> [: expression];
        | <constructor> ;
        | <using> ;
    ]...
};
```
+ constructor
If a value `a` of type struct `A`, we say `A` is _instantiated_ into _object_ `a`. To _instantiate_ a struct, we must guarantee each field of the object is initialized. Initialization is a two-step process. First, the compiler will automatically initialize fields that is declared with an expression. It will evaluate the expression then bind the result to the field. Then, the constructor will work on it and may _overwrite_ them. As an FP language, overwrite here is allowed because the former value will not be referred in any cases. constructor is implicitly static so it will not take up any dynamic memory.

+ using
```
<using> ->
    using <name> = <type-specifier>;
<using> ->
    using <name> < <struct-generic-parameter>... > = <type-specifier>;
```
Using provides us a way to make an alias for a type-specifier. In the scope, where `<name>` is supposed to be type, it is replaced with `<type-specifier>`. 
```
using Boo = (She) -> She;
using She = i32;
struct A
{
    using Yo<type T> = Widget<T>;
    using Reflect<type T> = (T t) -> T;
    Yo<i32> yo; // Same as Widget<i32> yo;
    Boo boo;    // Same as (She) -> She;
    Reflect<i32> a, b, c : (i32 t) -> i32 : t + 1; // c is binded to an anonymous function
};
```

## Expression

First we see some examples.

```
i32 a : 1;
i32 b : a + 1;
i32 c : 
{
    i32 u = 1;
    u + 1
}; // Same as b;

(i32 n) -> i32 Factorial : 
{
    if (n == 1) else n * Factorial(n - 1);
};  // Declare a function to compute factorial

(i32 n) -> i32 Fibo :
{
     if (n <= 1) 1
     else 
     {
         i32 last_but_one : Fibo(n-1), last : Fibo(n);
         Fibo(n-1) + Fibo(n)
     }
};

((T) -> R f, T arg) -> Cell lazy<type T, type R> :
{
    struct Cell { (T) -> R function ; T arg ; () -> R Evaluate : this.arg; } cell : { f, arg };
    cell
}; 
```

The top structure of _expression_ is

```
<expression> -> 
    <simple_expression> |
    {
        [declaration]...|
        <simple_expression>
    }
``` 
_Evaluating_ an _expression_ has two versions.
If we _evaluate_ a `<simple_expression>`, we simply replace the value it depends on with current value, and this value probably be passed to whoever needs it.
If we _evaluate_ a brace-quoted `<expression>`, we _evaluate_ each `<declaration>`, which means we will initialize those values one by one, and then we _evaluate_ `<simple_expression>`, and this value will be passed to the upper one.

### Scope

### Operators

### Function call

### Function overload resolution
