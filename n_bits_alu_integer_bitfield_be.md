> TODO

# Synopsys

Bitfield operations for an Arithmetic Logic Unit on integer n-bits values. 

* _X1_ : Value containing the bitfield to modify.
* _X2_ : Offset, starting from the MSB (`offset = 0`) of the first bit of the field.
* _X3_ : Width, number of bits of the field.

e.g., for a 16-bits value `0011111000000000`, the bitfield defined by _X2 = 1_ and _X3 = 5_ is `_01111__________`

let `empty` denote the n-bits constant full of '0', and `full` the n-bits constant full of '1'.

|Opcode|Operation|Description|
|---|---|---|
|"000"| _Q &larr; X1_ | Test bits on the bitfield {X2,X3}|
|"001"| _Q &larr; X1[n-1..n-X2+1] & `empty`[n-X2..n-X2-X3+1] & X1[n-X2-X3..0]_ | Clear bits on the bitfield {X2,X3}|
|"010"| _Q &larr; X1[n-1..n-X2+1] & not(X1[n-X2..n-X2-X3+1]) & X1[n-X2-X3..0]_ | Change bits on the bitfield {X2,X3}|
|"011"| _Q &larr; X1[n-1..n-X2+1] & 'full'[n-X2..n-X2-X3+1] & X1[n-X2-X3..0]_ | Set bits on the bitfield {X2,X3}|

## Condition codes

_Condition codes are evaluated **before** any change_

_Zero &larr;  (X1[n-X2..n-X2-X3+1] = "00...0") ? '1' : '0'_

_Negative &larr; X1(n - X2)_