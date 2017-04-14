# C Pointers

## What is a pointer?

_Ref: (Chapter 5, The C Programming Language)_

A pointer is a variable that contains the address of a(nother) variable.


## How to get address of an object?

_Ref: (Chapter 5.1 Pointers and Addresses, The C Programming Language)_

The unary operator `&` gives the address of an object, so the below
example variable `p` is assigned the address of `c`, and is said to
"point to" `c`.

```
char c = 'x';
char *p = &c;
```

The `&` operator only applies to objects in memory: variables and
array elements. It cannot be applies to expressions, constants, or
register variables.


## How to get variable value from a pointer?

_Ref: (Chapter 5.1 Pointers and Addresses, The C Programming Language)_

The unary operator `*` is the _indirection_ or _dereferencing_
operator; when applies to a pointer, it accesses the object the
pointer points to.

``` c
char c = 'x';
char *p = &c;
*p = 'z';  // value of variable `c` is now 'z'.
```


## What does pointer declaration mean?

_Ref: (Chapter 5.1 Pointers and Addresses, The C Programming Language)_

The declaration of pointer `cp`,

``` c
char *cp;
```

is intended as a mnemonic; it says that the expression `*cp` is a
`char`.


## What pointers are constrained to?

_Ref: (Chapter 5.1 Pointers and Addresses, The C Programming Language)_

A pointer is constrained to point to a particular kind of object:
every pointer points to a specific data type. There is one exception:
"pointer to `void`" is used to hold any type of pointer but cannot be
dereferenced itself.


## What do pointer function arguments enable?

_Ref: (Chapter 5.2 Pointers and Function Arguments, The C Programming Language)_

Pointer arguments enable a function to access and change objects in
the function that called it.


## What is the relationship between pointers and arrays?

_Ref: (Chapter 5.3 Pointers and Arrays, The C Programming Language)_

Any operation that can be achieved by array subscripting can also be
done with pointers. The pointer version will in general be faster but,
at least to the uninitiated, somewhat harder to understand.

``` c
int a[10];
int *pa = &a[0];

assert(*(pa + 1) == a[1]);
assert(*(pa + 2) == a[2]);
// etc.
```


Since the name of an array is a synonym for the location of the
initial element, the assignment `pa = &a[0]` can also be written as:

``` c
pa = a;
```

## What is an alternative way to reference an array element?

_Ref: (Chapter 5.3 Pointers and Arrays, The C Programming Language)_

A reference to `a[i]` can also be written as `*(a + i)`. In evaluating
`a[i]`, C converts it to `*(a + i)` immediately; the two forms are
equivalent.

Applying the operator _&_ to both parts of this equivalence, it
follows that `&a[i]` and `a+i` are also identical: `a+i` is the
address of `i`-th element beyond `a`.

In short, an array-and-index expression is equivalent to one written
as a pointer and offset.


## What is one difference between an array name and a pointer?

_Ref: (Chapter 5.3 Pointers and Arrays, The C Programming Language)_

A pointer is a variable, so `pa=a` and `pa++` are legal. But an array
name is not a variable, so `a=pa` and `a++` are illegal.

As formal parameters in a function definition `char a[]` and `char *a`
are equivalent; we prefer the latter because it says more explicitly
that the parameter is a pointer.


## How to pass a sub-array to a function?

_Ref: (Chapter 5.3 Pointers and Arrays, The C Programming Language)_

It is possible to pass part of an array to a function, by passing a
pointer to the beginning of the sub-array. For example, if `a` is an
array:

``` c
    f(&a[2])
```

and

``` c
    f(a + 2)
```

both pass to the function `f` the address of the sub-array that starts
at `a[2]`. Within `f`, the parameter declaration can read:

``` c
    f(int arr[]) { /* ... */ }
```

or

``` c
    f(int *arr) { /* ... */ }
```

So as far as `f` is concerned, the fact that the parameter refers to
part of a larger array is of no consequence.


## Are pointers and ints interchangeable?

_Ref: (Chapter 5.4 Address Arithmetic, The C Programming Language)_

Pointers and integers are NOT interchangeable. Zero is the sole
exception: the constant zero may be assigned to a pointer, and a
pointer may be compared with the constant zero.

The symbolic constant NULL is often used in place of zero, as a
mnemonic to indicate more clearly that this is a special value for a
pointer.


## What are some valid and invalid pointer operations?

_Ref: (Chapter 5.4 Address Arithmetic, The C Programming Language)_

The valid pointer operations are assignment of pointers of the same
type, adding or subtracting a pointer and an integer, subtracting or
comparing two pointers to members of the same array, and assigning or
comparing to zero. All other pointer arithmetic is illegal.

It is not legal to add two pointers, or to multiply or divide or shift
or mask them, or to add `float` or `double` to them, or even, except
for `void *`, to assign a pointer of one type to a pointer of another
type without a cast.
