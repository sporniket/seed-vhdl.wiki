# Synopsis

A.k.a shift register, transform a sequence of bits, starting from the Most Significant Bit (MSB), into an n-bit value.

## Requires

* [[n_x_m_bits_joiner_be_msb]]

## Parameters

|Name|Type|Default|Description|
|---|---|---|---|
|width|integer|1|The width of the register|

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
|x|in|hi|the next bit|

## Output signals

_Outputs are updated only when `oe` or `rst` are asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|vc(width - 1 downto 0)|the value being deserialized|
|q_bar|out|vc(width - 1 downto 0)|the negated value of `q`|
|q_clk|out|hi|Pulse signaling an update from the output|
|q_strobe|out|hi|output strobe, asserted every `width` when the LSB (Least Significant Bit) has been joined, meaning that `q` holds the final result|

## Test bench

_When `rst` is asserted, the expected value is tested without clock pulse_

## Constant values

* `width := 5`

## Test descriptors

| rst | oe | cs | x | q | q_bar | q_clk | q_strobe |
|---|---|---|---|---|---|---|---|
| hi_asserted | hi_negated | hi_negated | '1' | "00000" | "11111" | '0' | '0' |
| hi_negated | hi_asserted | hi_negated | '1' | "00000" | "11111" | '0' | '0' |
| hi_negated | hi_asserted | hi_asserted | '1' | "00001" | "11110" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | '0' | "00010" | "11101" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | '1' | "00101" | "11010" | '1' | '0' |
| hi_negated | hi_negated | hi_asserted | '1' | "00101" | "11010" | '0' | '0' |
| hi_negated | hi_asserted | hi_negated | '0' | "01010" | "10101" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | '1' | "10101" | "01010" | '1' | '1' |
| hi_negated | hi_asserted | hi_asserted | '0' | "01010" | "10101" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | '0' | "10100" | "01011" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | '0' | "01000" | "10111" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | '0' | "10000" | "01111" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | '0' | "00000" | "11111" | '1' | '1' |
