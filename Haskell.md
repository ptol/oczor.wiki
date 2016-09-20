# Some differences from Haskell #
# Functions #
<table> <tbody> <tr> <td> <pre lang='haskell'><code>
foo :: Int -> Int
foo 1 = 2
foo 2 = 3


map (\x -> x + 1) list

</code></pre> </td> <td> <pre lang='haskell'><code>
foo : Int => Int
foo = case
  1 => 2
  2 => 3
  
map (x => x + 1) list -- \ is optional
</code></pre> </td> </tr> </tbody> </table>


# Case #
<table><tbody><tr><td><pre lang='haskell'><code>
foo = 2
case x of
  1 -> 2
  x | x == foo -> 3
</code></pre></td><td><pre lang='haskell'><code>
foo = 2
x # case -- (#) == (&)
  1 => 2
  ^foo => 3 -- pattern with external variable
</code></pre></td></tr></tbody></table>




# Records #


<table><tbody><tr><td><pre lang='haskell'><code>
data FooBar = Point { 
  foo :: Int,  
  bar :: String
}
p = Point {foo = 1, bar = "bar"}
p2 = p {foo = 2}
valFoo = foo p
</code></pre></td><td><pre lang='haskell'><code>
type FooBar = 
  foo : Int
  bar : String
  
p = (foo = 1, bar = "bar")
p2 = p with foo = 2
valFoo = p.foo
</code></pre></td></tr></tbody></table>

# Tuples #
Tuple is a record with itemN labels
<table><tbody><tr><td><pre lang='haskell'><code>
foo = (1, 2)
</code></pre></td><td><pre lang='haskell'><code>
foo = (1, 2) -- same as foo = (item1 = 1, item2 = 2)
</code></pre></td></tr></tbody></table>


# Modules #

The name of the module is defined by file path

<table><tbody><tr><td><pre lang='haskell'><code>
module Oczor.Bar where
foo = 1

import Oczor.Bar
bar = foo

</code></pre></td><td><pre lang='haskell'><code>
oczor/bar.oc
foo = 1

import oczor.bar
bar = foo
</code></pre></td></tr></tbody></table>



# Types #

Oczor uses records instead of Type Constructors 

<table><tbody><tr><td><pre lang='haskell'><code>
data Maybe a = Nothing | Just a

maybe :: b -> (a -> b) -> Maybe a -> b
maybe n _ Nothing  = n
maybe _ f (Just x) = f x


</code></pre></td><td><pre lang='haskell'><code>
type Maybe a = none | just : a -- none is a constant with type None

maybe : b, (a => b), Maybe a => b
maybe = case
  n _ ^none => n
  _ f (just = x) => f x
</code></pre></td></tr></tbody></table>


# Classes #

<table><tbody><tr><td><pre lang='haskell'><code>
class Show a where
  show :: a -> String

instance Show Int where
  show x = "Int"
</code></pre></td><td><pre lang='haskell'><code>
class show a : a => String


instance Int show x = "Int"


</code></pre></td></tr></tbody></table>
