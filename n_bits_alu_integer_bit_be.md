> TODO
# Synopsis

Bit operations for an Arithmetic Logic Unit on integer n-bits values.

|Opcode|Operation|Description|
|---|---|---|
|"00"| _Q &larr; X1_ | Test bit at position X2|
|"01"| _Q &larr; X1[n-1..X2+1] & '0' & X1[X2-1..0]_ | Clear bit at position X2|
|"10"| _Q &larr; X1[n-1..X2+1] & not(X1(X2)) & X1[X2-1..0]_ | Change bit at position X2|
|"11"| _Q &larr; X1[n-1..X2+1] & '1' & X1[X2-1..0]_ | Set bit at position X2|

## Condition codes

_Zero &larr; X1(X2) `-- Before changing the bit`_
