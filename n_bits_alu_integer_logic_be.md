> TODO
# Synopsis

Boolean operations for an Arithmetic Logic Unit on integer n-bits values.

| Not | Opcode | Operation | Description |
|---|---|---|---|
| '0' | "00" |_Q &larr; X1_ | Identity |
| '0' | "01" |_Q &larr; X1 or X2_ | Bitwise OR |
| '0' | "10" |_Q &larr; X1 eor X2_ | Bitwise EOR (Exclusive OR) |
| '0' | "11" |_Q &larr; X1 and X2_ | Bitwise AND |
| '1' | "00" |_Q &larr; not(X1)_ | Bitwise NOT |
| '1' | "01" |_Q &larr; not(X1 or X2)_ | Bitwise NOR |
| '1' | "10" |_Q &larr; not(X1 eor X2)_ | Bitwise NEOR |
| '1' | "11" |_Q &larr; not(X1 and X2)_ | Bitwise NAND |
