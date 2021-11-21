# Synopsis

A.k.a shift register, transform a given value into it's sequence of bits, starting from the Most Significant Bit (MSB).

## Requires

* [[n_x_m_bits_slicer_be_msb]]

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
|x|in|vc(width - 1 downto 0)|data to serialize|
|x_strobe|in|hi|data strobe : when asserted at leading clock edge, the register loads its value from `x`, and outputs the MSB is to `q`|

## Output signals

_Outputs are updated only when `oe` or `rst` are asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|hi|the next bit, starting from the MSB|
|q_bar|out|lo|the negated value of `q`|
|q_clk|out|hi|Pulse signaling an update from the output|
|q_strobe|out|hi|output strobe, asserted when `q` is the LSB (Least Significant Bit)|

## Test bench

_When `rst` is asserted, the expected value is tested without clock pulse_

## Constant values

* `width := 5`
* `x := "10101"`

## Test descriptors

| rst | oe | cs | x_strobe | q | q_bar | q_clk | q_strobe |
|---|---|---|---|---|---|---|---|
| hi_asserted | hi_negated | hi_negated | hi_negated | '0' | '1' | '0' | '0' |
| hi_negated | hi_asserted | hi_negated | hi_asserted | '0' | '1' | '0' | '0' |
| hi_negated | hi_asserted | hi_asserted | hi_asserted | '1' | '0' | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | hi_negated | '0' | '1' | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | hi_negated | '1' | '0' | '1' | '0' |
| hi_negated | hi_negated | hi_asserted | hi_negated | '1' | '0' | '0' | '0' |
| hi_negated | hi_asserted | hi_negated | hi_negated | '0' | '1' | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | hi_negated | '1' | '0' | '1' | '1' |
| hi_negated | hi_asserted | hi_asserted | hi_negated | '0' | '1' | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | hi_negated | '0' | '1' | '1' | '0' |
