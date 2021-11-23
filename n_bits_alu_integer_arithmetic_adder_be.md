# Synopsis

Addition for an Arithmetic Logic Unit on integer n-bits values.

_Q &larr; X1 + X2 + CARRY_

## Condition codes

_Zero &larr; (Q = "00...0") ? '1' : '0'_

_Negative &larr; Q(N-1)_

_Carry &larr; Q(N) `-- Before troncation to n bits`

_Overflow &larr; (X1(N - 1) AND X2(N - 1) AND NOT(Q(N - 1))) OR ()

## Parameters

|Name|Type|Default|Description|
|---|---|---|---|
|width|integer|32|The width of the values|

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
|x_carry|in|hi|carry bit, add one to the result when asserted|
|x1|in|vc(width - 1 downto 0)|left operand|
|x2|in|vc(width - 1 downto 0)|right operand|

## Output signals

_Outputs are updated only when `oe` or `rst` are asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|vc(width - 1 downto 0)|the result|
|q_carry|out|hi|Asserted when there is a carry|
|q_clk|out|hi|Pulse signaling an update from the output|
|q_negative|out|hi|Asserted when the MSB of the result is asserted|
|q_overflow|out|hi|Asserted when the result cannot be represented on a n-bits value|
|q_zero|out|hi|Asserted when the result is zero|

## Test bench

_When `rst` is asserted, the expected value is tested without clock pulse_

## Constant values

* `width := 2`

## Test descriptors

| rst | oe | cs | x_carry | x1 | x2 | q | q_carry | q_clk | q_negative | q_overflow | q_zero |
|---|---|---|---|---|---|---|---|---|---|---|---|
| hi_asserted | hi_negated | hi_negated | '1' | "10" | "01" | "00" | '0' | '0' | '0' | '0' | '1' |
| hi_negated | hi_negated | hi_asserted | '0' | "00" | "00" | "00" | '0' | '0' | '0' | '0' | '1' |
| hi_negated | hi_asserted | hi_negated | '0' | "00" | "01" | "00" | '0' | '1' | '0' | '0' | '1' |
| hi_negated | hi_asserted | hi_asserted | '0' | "00" | "01" | "01" | '0' | '1' | '0' | '0' | '0' |
| hi_negated | hi_asserted | hi_asserted | '0' | "00" | "10" | "10" | '0' | '1' | '1' | '0' | '0' |
| hi_negated | hi_asserted | hi_asserted | '0' | "00" | "11" | "11" | '0' | '1' | '1' | '0' | '0' |
| hi_negated | hi_asserted | hi_asserted | '0' | "01" | "01" | "10" | '0' | '1' | '1' | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | '0' | "01" | "10" | "11" | '0' | '1' | '1' | '0' | '0' |
| hi_negated | hi_asserted | hi_asserted | '0' | "01" | "11" | "00" | '1' | '1' | '0' | '0' | '1' |
| hi_negated | hi_asserted | hi_asserted | '0' | "10" | "10" | "00" | '1' | '1' | '1' | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | '0' | "10" | "11" | "01" | '1' | '1' | '0' | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | '0' | "11" | "11" | "10" | '1' | '1' | '1' | '0' | '0' |
