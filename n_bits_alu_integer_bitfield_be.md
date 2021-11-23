> TODO

# Synopsys

Bitfield operations for an Arithmetic Logic Unit on integer n-bits values. 

## Operands

* _X1_ : Value containing the bitfield to modify.
* _X2_ : Offset, starting from the MSB (`offset = 0`) of the first bit of the field.
* _X3_ : Width, number of bits of the field.

e.g., for a 16-bits value `0011111000000000`, the bitfield defined by _X2 = 1_ and _X3 = 5_ is `_01111__________`

|Opcode|Operation|Description|
|---|---|---|
|"00"| _Q &larr; X1_ | Test bits at position X2|
|"01"| _Q &larr; X1[n-1..X2+1] & '0' & X1[X2-1..0]_ | Clear bit at position X2|
|"10"| _Q &larr; X1[n-1..X2+1] & not(X1(X2)) & X1[X2-1..0]_ | Change bit at position X2|
|"11"| _Q &larr; X1[n-1..X2+1] & '1' & X1[X2-1..0]_ | Set bit at position X2|