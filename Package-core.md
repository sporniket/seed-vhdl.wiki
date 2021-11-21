# Synopsis

## Semantic subtypes of `std_logic`

The semantic is based on whether a value is seen as : 

* Either **Active High**, `hi`: a value is _asserted_ when it is `'1'`, _negated when it is `'0'` ;
* Or **Active Low**, `lo` : a value is _asserted_ when it is `'0'`, _negated when it is `'1'` .

For each semantic, their is :

* A `leading_edge`, when a signal transitions to the _asserted_ value ;
* A `trailing_edge`, when a signal transitions to the _negated_ value.

_The semantic is purely a convention to help the developper writing self documented code. It is not enforced._

## Short name of `std_logic_vector`

`std_logic_vector` is subtyped with `vc`.
