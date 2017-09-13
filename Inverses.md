# Inverses

A new feature of Jelly is the ability to find the inverse of a function. The inverse can only be found for monadic atoms and monadic chains. Using the quick `ɦ` will allow you to access this feature. For example, given a monad `F` and a monad `G` whose inverse is `H`, using `FGɦ` is equivalent to the monadic chain `GFH`.

## Use Cases

Pattern|Arity|Equivalent
-|-|-
`FGɦ`|1|`H(F(G(z)))`
`+Gɦ`|2|`H(G(x)+G(y))`

`G` could be a single monadic atom, but typically this would not save you any bytes as most 1-byte monads also have a 1-byte inverse. For example, `H` is halve and `Ḥ` is double. A more likely use case is where `G` is referring to a monadic chain such as `AB$`, `Ç`, or `...µ`. In this case, the atoms used in the monadic chain are limited. You may only apply atoms with known inverses. These are displayed in the table below. Also, you may only use either monads, dyad-nilad pairs, or nilad-dyad pairs in its definition. 

## Known Inverses

Monad|Inverse|Description
-|-|-
`Ṡ`|self|Conjugate; only for complex **z**.
`N`|self|Negative; compute **−z**.
`C`|self|Complement; compute **1 − z**.
`İ`|self|Inverse; compute **1 ÷ z**.
reverse
transpose
grade up
identity
increment
decrement
