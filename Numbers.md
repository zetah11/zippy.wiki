# Numeric types

Storing a number on a computer involves a tradeoff between precision and efficiency. Zippy aims to support constrained environments, and so the language favors being explicit about the acceptable levels of imprecision.

## `delta` types

The most straightforward numeric types are ranges of integers and integer multiples of some smallest value (the delta). The zippy compiler can efficiently store and use these types by storing the integer component and keeping the delta implicit. The most general form of a `delta` type is

```
lo upto hi delta d
lo thru hi delta d
```

where `lo`, `hi`, and `d` are expressions that evaluate to a number. A range denoted by `lo upto hi` includes all values of the form `lo + n * d` where `n` is an integer larger than zero and `lo + n * d` is less than `hi`. Ranges denoted with `thru` also include `hi` if it is of the same form.

If the `delta` part is omitted, it is assumed to be one (so a range by itself denotes an integer range).

```
type Int = -2**31 upto 2**31
type SomeEvens = 0 thru 100 delta 2
type Normal = -1 thru 1 delta 2**-30
```

## `digits` types

`delta` types are uniformly spaced in their range. `digits` types specify a minimum required number of significant digits. The most general form is

```
digits n
```

where `n` is some expression that evaluates to a positive number. This type includes values that can be written on the form `a * b^e`, where `a` is a number between `1` and `10` with `n` significant digits.

```
type Float64 = digits 15
```

## `bits` types

A `bits` type denotes the type of a bit vector with a given number of bits. These can be used to perform bitwise operations like complements, `and`, `or`, and so on. The most general form is

```
bits n
```

where `n` is some expression that evaluates to a non-negative number. This type includes all numbers which can be written using `n` bits.

```
type Octet = bits 8
type Nibble = bits 4
type Ascii = bits 7
```

## Modifiers

### Ranges

Any numeric type may be preceded with a range, in which case only the numbers that lie in that range are valid members of the type. Ranges look like

```
lo upto hi
lo thru hi
```

`upto` includes the lower but excludes the upper bound, while `thru` includes both. Ranges are mandatory on `delta` types. A type like `bits n` with no explicit bounds implicitly has the bounds `0 upto 2**n`.

```
type Digit = 0 thru 9 delta 1
type Normal = -1 thru 1 digits 15
type Rare = 5 upto 15 bits 10
```

### Wrapping bounds

Any numeric type can be preceded by the `mod` keyword, in which case overflowing operations semantically "wrap around" the range. `mod` does nothing on an empty type.

```
type Interesting = mod -1 upto 10 delta 0.1
type Small = mod -1 thru 1 digits 15
type RngState = mod bits 256 
```

### Saturating bounds

TODO

## Semantics

Arithmetic and bitwise operations are defined for some numeric types.

|                                     | `delta` | `digits` | `bits` |
| ----------------------------------- | ------- | -------- | ------ |
| Basic arithmetic (`+`, `-`, `*`)    | Yes     | Yes      | Yes    |
| (Rounding) division (`//`, `mod`)   | Yes     | Yes      | Yes    |
| Binary bitwise (`and`, `or`, `xor`) | Yes     | No       | Yes    |
| Bitwise complement (`not`)          | No      | No       | Yes    |

Casting division like `(/): Int -> Int -> Num` may be implemented manually.

Semantically, every individual numeric operation works "mathematically" - every operand is converted to an unbounded, infinite precision value upon which the operation itself is applied. Then, that *exact* result is attempted a fallible conversion into the target type. If the value is outside the bounds of the target type, then the operation crashes, wraps, or saturates (depending on the target type behavior). The value is also rounded to the closest approximation within that target type. 

```
(not 1) : bits 3 = 2
(0.5 * 1.5) : 0 upto 10 delta 0.1 = 0.8  -- or 0.7
(0.1 + 1234) : digits 4 = 1234  -- or 1234.1
```

A specific set of operations are illegal, such as division by zero. These always fail.

## Approximation

A special operator `~` can be used to test for approximate equality. This operator is built-in to the language itself and not shadowable. Its left argument can be any expression with a numeric type, but its right argument must be a numeric literal. Its semantics consist in evaluating the left expression, and then comparing its result to the literal: the literal is treated as both the point of comparison, and also as a specification for the amount of precision for the comparison. Specifically, the comparison evaluates to true if the evaluated value rounds to the given literal, and false otherwise.

```
0.123 ~ 0.1      -- true, 0.123 in [0.05, 0.15)
0.1 + 0.2 ~ 0.3  -- true, 0.1 + 0.2 in [0.25, 0.35)
0.5 ~ 0          -- false, 0.5 not in [-0.5, 0.5)
6 ~ 100          -- false, 6 not in [50, 150)
```

Equivalently, for a number like `1.23`, all the values which round to it are in the range `[1.225, 1.235)`, and so the comparison can be done by checking if the number falls in this range.

TODO: Specify which rounding method is used (e.g. does `-50` round to `0` or `-100`?). *Probably* rounding half up or half away from zero is most reasonable in single-comparison cases like these.

## Representation

The language places no requirements on or guarantees about the representation of these types. As long as the given requirements are satisfied, any representation is permitted. If an implementation is unable to represent a given numeric type in any way, it must error at compile time. This means that the compiler will never use a 32-bit float to represent a type like `digits 10`, since that would not be precise enough. It can, however, use an arbitrary-precision type, a 64-bit (or even bigger) float, or it can error.

Still, there are some obvious ways of representing certain numeric types. `delta` types work nicely as fixed-point types, `digits` types as floating-point types, and `bits` types as any chunk of memory large enough to contain that many bits.

## Casts (WIP)

Because of the (lack of) representation guarantees above, casts between numbers work purely numerically to guarantee consistent behavior across implementations.

| Cast type         | Behavior       |
| ----------------- | -------------- |
| `delta -> digits` | Approximating  |
| `digits -> delta` | Approximating  |
| `delta -> bits`   | Fixed-point    |
| `bits -> delta`   | Fixed-point    |
| `digits -> bits`  | Floating-point |
| `bits -> digits`  | Floating-point |

1. **Approximating casts** return whichever value in the target type is the closest to the given one.
2. **Fixed-point casts** work with the bitwise representation of the integer component of a `delta` type. If the `delta` type has a range consisting only of non-negative values, then the bitwise representation of the integer component is unsigned. Otherwise, it is given in two's complement.
3. **Floating-point casts** work with the number as represented by a base-two floating point value (preferrably in a format similar to one of ones defined by IEEE-754)

## Number

There is a final, unnameable type which the compiler refers to as `<number>`. Because the bounds and expressions in these types may themselves be arbitrary type-checked numbers, we need some kind of "base" type to prevent an infinite regress. This type is meant to be a truly arbitrary-precision, unbounded numeric type, but the compiler is allowed and encouraged to do its absolute best to never see one at runtime (including erroring at compile time if it can't statically reduce it).

----

## Rationale

The basic idea here is that perfectly precise math is cool, but unsuitable for situations like baremetal machines or bootloaders where the only thing you really have is stack (if even that). Types like `int`, `float`, and so on are a nice compromise - they let us represent the majority of the numbers we care about, while still being able to efficiently use the hardware support for numbers. But they're arguably a bit too general purpose. `int` in C gets used for array indicies, sizes, integers, bitvectors, and even as fixed-point types. This makes it easy to mix up values that are completely unrelated, but more pressingly, it makes the type only *kind of* suitable for all these types - if you don't specify the size and representation of a type like `int`, you make it less usable for bit twiddling even if you give the compiler more room to do funky stuff with the hardware, but if you do specify size and representation, then now you have to choose something that works well for all these widely different purposes.

The problem, as I see it, is that a type like `int` carries no semantic information - it doesn't say anything about what you are going to do with it. Types like `uint16_t`, `int_fast32_t`, `size_t`, and so on, do. They tell you "I need exactly 16 bits and don't interpret them as anything else", "I need to represent something that fits in at least 32 bits, but do it in the most efficient way", or "I need to represent the size of some chunk of memory".

A nice alternative comes from the tradition of Pascal, and especially Ada. The idea here is to specify numbers in terms of ranges, like `type Integer is range -(2**31) .. 2**31 - 1;` for a 32-bit signed integer or `type Natural is mod 2**64;` for a 64-bit unsigned one. Ada also supports fixed- and floating-point types, described in similarly semantic ways. One problem with Ada's approach, which is sadly common in nearly all major languages, is that it confuses representation and semantics. `range`s have bounds checking, while `mod`s don't. But `range`s are also required to be signed and (nearly) symmetric around zero, so `type Natural is range 0 .. 2**64 - 1;` is actually a 65-bit natural, not a 64-bit one.

The approach as outlined in this document might seem complex, but I think the core of it is actually fairly intuitive. Starting from a basic idea of some "ideal" math which we want to approximate to within some acceptable degree of error. `delta` describes a delta, `digits` describe digits, `bits` describe bits, and they do more or less what you expect them to in an easily controllable fashion. And I think the end result is nice - the user is given some very powerful tools for writing correct code, and the majority of the compiler can be simplified quite a bit.