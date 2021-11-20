# Synopsis

Deserialize a sequence of _N_ values of _M_ bits into a _N×M_ bits value, starting from the Most Significant Slice (MSS). When _M = 1_, this is a deserializer.

## Parameters

|Name|Type|Default|Description|
|---|---|---|---|
|slice_count|integer|32|The number of slices|
|slice_width|integer|1|The width of each slice|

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
|x|in|vc(slice_width - 1 downto 0)|a slice of the full data|

## Output signals

_Outputs are updated only when `oe` or `rst` are asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|vc(slice_count * slice_width - 1 downto 0)|the value being deserialized|
|q_bar|out|vc(slice_count * slice_width - 1 downto 0)|the negated value of `q`|
|q_clk|out|hi|Pulse signaling an update from the output|
|q_strobe|out|hi|output strobe, asserted every `channel_count` when the LSS (Least Significant Slice) has been joined, meaning that `q` holds the final result|

## Test bench

_When `rst` is asserted, the expected value is tested without clock pulse_

## Constant values

* `slice_count := 5`
* `slice_width := 2`

## Test descriptors

| rst | oe | cs | x | q | q_bar | q_clk | q_strobe |
|---|---|---|---|---|---|---|---|
| hi_asserted | hi_negated | hi_negated | "11" | "0000000000" | "1111111111" | '0' | '0' |
| hi_negated | hi_asserted | hi_negated | "11" | "0000000000" | "1111111111" | '0' | '0' |
| hi_negated | hi_asserted | hi_asserted | "10" | "0000000010" | "1111111101" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | "01" | "0000001001" | "1111110110" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | "10" | "0000100110" | "1111011001" | '1' | '0' |
| hi_negated | hi_negated | hi_asserted | "10" | "0000100110" | "1111011001" | '0' | '0' |
| hi_negated | hi_asserted | hi_negated | "01" | "0010011010" | "1101100101" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | "10" | "1001101010" | "0110010101" | '1' | '1' |
| hi_negated | hi_asserted | hi_asserted | "00" | "0110101000" | "1001010111" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | "00" | "1010100000" | "0101011111" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | "00" | "1010000000" | "0101111111" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | "00" | "1000000000" | "0111111111" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | "00" | "0000000000" | "1111111111" | '1' | '1' |
