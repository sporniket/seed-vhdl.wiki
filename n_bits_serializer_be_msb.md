# Synopsis

A.k.a shift register, transform a given value into it's sequence of bits, starting from the Most Significant Bit (MSB).

## Parameters

|Name|Type|Default|Description|
|---|---|---|---|
|width|integer|32|The width of the serialized value|

# Ports

## Control signals

|Name|Direction|Type|Description|
|---|---|---|---|
|rst|in|hi|asynchronous reset : value is reset to «zero»|
|clk|in|hi|clock : on leading edge, the state is updated|
|cs|in|hi|chip select : when asserted at leading clock edge, input data is used|
|oe|in|hi|output enable : when asserted at leading clock edge, the output is updated|

## Input signals

_Inputs are used only when `cs` is asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|ds|in|hi|data strobe : when asserted at leading clock edge, the register loads its value from `x` ; when `oe` is asserted, the MSB is available at `q`|
|x|in|vc(width - 1 downto 0)|data to serialize|

## Output signals

_Outputs are updated only when `oe` or `rst` are asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|hi|the next bit, starting from the MSB|
|q_bar|out|lo|the negated value of `q`|
|q_ack|out|hi|'ACKnowledge', asserted when `q` is the LSB (Least Significant Bit)|

## Test bench

_When `rst` is asserted, the expected value is tested without clock pulse_