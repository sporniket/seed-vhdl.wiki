# Synopsis

Serialize a _N×M_ bits value into a sequence of _N_ values of _M_ bits, starting from the Most Significant Slice (MSS). When _M = 1_, this is a serializer.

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
|x|in|vc(slice_count * slice_width - 1 downto 0)|data to slice|
|x_strobe|in|hi|data strobe : when asserted at leading clock edge, the register loads its value from `x` , and outputs the MSS to `q`|

## Output signals

_Outputs are updated only when `oe` or `rst` are asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|vc(slice_width - 1 downto 0)|the next slice, starting from the MSS|
|q_bar|out|vc(slice_width - 1 downto 0)|the negated value of `q`|
|q_clk|out|hi|Pulse signaling an update from the output|
|q_strobe|out|hi|output strobe, asserted when `q` is the LSS (Least Significant Slice)|

# Test bench

_When `rst` is asserted, the expected value is tested without clock pulse_

## Constant values

* `slice_count := 5`
* `slice_width := 2`
* `x := "1001100110"`

## Test descriptors

| rst | oe | cs | x_strobe | q | q_bar | q_clk | q_strobe |
|---|---|---|---|---|---|---|---|
| hi_asserted | hi_negated | hi_negated | hi_negated | "00" | "11" | '0' | '0' |
| hi_negated | hi_asserted | hi_negated | hi_asserted | "00" | "11" | '0' | '0' |
| hi_negated | hi_asserted | hi_asserted | hi_asserted | "10" | "01" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | hi_negated | "01" | "10" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | hi_negated | "10" | "01" | '1' | '0' |
| hi_negated | hi_negated | hi_asserted | hi_negated | "10" | "01" | '0' | '0' |
| hi_negated | hi_asserted | hi_negated | hi_negated | "01" | "10" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | hi_negated | "10" | "01" | '1' | '1' |
| hi_negated | hi_asserted | hi_asserted | hi_negated | "00" | "11" | '1' | '0' |
| hi_negated | hi_asserted | hi_asserted | hi_negated | "00" | "11" | '1' | '0' |
