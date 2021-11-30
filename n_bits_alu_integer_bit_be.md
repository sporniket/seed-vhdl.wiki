# Synopsis

Bit operations for an Arithmetic Logic Unit on integer n-bits values.

|Opcode|Operation|Description|
|---|---|---|
|"00"| _Q &larr; X1_ | Test bit at position X2|
|"01"| _Q &larr; X1[n-1..X2+1] & '0' & X1[X2-1..0]_ | Clear bit at position X2|
|"10"| _Q &larr; X1[n-1..X2+1] & not(X1(X2)) & X1[X2-1..0]_ | Change bit at position X2|
|"11"| _Q &larr; X1[n-1..X2+1] & '1' & X1[X2-1..0]_ | Set bit at position X2|

## Condition codes

_Zero &larr; not X1(X2) `-- Before changing the bit`_

## Parameters

|Name|Type|Default|Description|
|---|---|---|---|
|width|integer|32|The width of the values, SHOULD be a power of 2|

# Ports

## Control signals

|Name|Direction|Type|Description|
|---|---|---|---|
|rst|in|hi|asynchronous reset : value is reset to «zero»|
|clk|in|hi|clock : on leading edge, the state is updated|
|cs|in|hi|chip select : when asserted at leading clock edge, input data is loaded|
|oe|in|hi|output enable : when asserted at leading clock edge, the output is updated|

## Input signals

_Inputs are used only when `cs` is asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|x_opcode|in|vc(1 downto 0)|operation code (see synopsys)|
|x1|in|vc(width - 1 downto 0)|left operand|
|x2|in|vc(width - 1 downto 0)|right operand, the value is wrapped around n (_x2' &larr;  x2 modulo n_)|

## Output signals

_Outputs are updated only when `oe` or `rst` are asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|vc(width - 1 downto 0)|the result|
|q_carry|out|hi|'0'|
|q_clk|out|hi|Pulse signaling an update from the output|
|q_negative|out|hi|'0'|
|q_overflow|out|hi|'0'|
|q_zero|out|hi|Asserted according to the initial value of the target bit|

## Test bench

_When `rst` is asserted, the expected value is tested without clock pulse_

## Constant values

* `width := 2`

## Test descriptors

| rst | oe | cs | x_opcode | x1 | x2 | q | q_carry | q_clk | q_negative | q_overflow | q_zero |
|---|---|---|---|---|---|---|---|---|---|---|---|
| hi_asserted | hi_negated | hi_negated | "10" | "10" | "00" | "00" | '0' | '0' | '0' | '0' | '1' |
| hi_negated | hi_negated | hi_asserted | "00" | "01" | "00" | "00" | '0' | '0' | '0' | '0' | '1' |
| hi_negated | hi_asserted | hi_negated | "00" | "01" | "01" | "01" | '0' | '1' | '0' | '0' | '0' |
| hi_negated | hi_asserted | hi_asserted | "00" | "01" | "01" | "01" | '0' | '1' | '0' | '0' | '1' |
| hi_negated | hi_asserted | hi_asserted | "01" | "01" | "10" | "00" | '0' | '1' | '0' | '0' | '0' |
| hi_negated | hi_asserted | hi_asserted | "01" | "01" | "11" | "00" | '0' | '1' | '0' | '0' | '1' |
| hi_negated | hi_asserted | hi_asserted | "10" | "01" | "00" | "00" | '0' | '1' | '0' | '0' | '0' |
| hi_negated | hi_asserted | hi_asserted | "10" | "01" | "01" | "11" | '0' | '1' | '0' | '0' | '1' |
| hi_negated | hi_asserted | hi_asserted | "11" | "01" | "00" | "01" | '0' | '1' | '0' | '0' | '0' |
| hi_negated | hi_asserted | hi_asserted | "11" | "01" | "01" | "11" | '0' | '1' | '0' | '0' | '1' |
