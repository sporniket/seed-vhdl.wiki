# Synopsis

Demuxer that outputs a stream of n-bit value into a k×n-bits value representing the concatenation of k channels of n-bits values.

## Parameters

|Name|Type|Default|Description|
|---|---|---|---|
|channel_count|positive|2|The number of channels|
|channel_width|integer|32|The width of each channel|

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
|x|in|vc(channel_width - 1 downto 0)|the muxed value|
|x_latch|in|hi|when asserted, the channels that are not selected keep their value ; when negated, thoses channels are zeroed|
|x_sel|in|natural range 0 to channel_count - 1|The channel to select|


## Output signals

_Outputs are updated only when `oe` or `rst` are asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|vc(channel_count * channel_width - 1 downto 0)|The concatenation of the k channels `x(k-1) & ... & x(0)`|
|q_clk|out|hi|Pulse signaling an update from the output|

## Test bench

_When `rst` is asserted, the expected value is tested without clock pulse_

## Constant values

* `channel_count := 2`
* `channel_width := 2`

## Test descriptors

| rst | oe | cs | x | x_latch | x_sel | q | q_clk |
|---|---|---|---|---|---|---|---|
| hi_asserted | hi_negated | hi_negated | "10" | hi_asserted | 0 | "0000" | '0' |
| hi_asserted | hi_negated | hi_negated | "10" | hi_asserted | 1 | "0000" | '0' |
| hi_negated | hi_asserted | hi_negated | "10" | hi_asserted | 1 | "0000" | '0' |
| hi_negated | hi_asserted | hi_negated | "01" | hi_asserted | 0 | "0000" | '0' |
| hi_negated | hi_asserted | hi_asserted | "01" | hi_asserted | 0 | "0001" | '1' |
| hi_negated | hi_asserted | hi_asserted | "10" | hi_asserted | 1 | "1001" | '1' |
| hi_negated | hi_asserted | hi_negated | "11" | hi_asserted | 0 | "1001" | '0' |
| hi_negated | hi_negated | hi_asserted | "11" | hi_asserted | 0 | "1001" | '0' |
| hi_negated | hi_negated | hi_asserted | "00" | hi_asserted | 1 | "1001" | '0' |
| hi_negated | hi_asserted | hi_negated | "10" | hi_asserted | 0 | "0011" | '1' |
| hi_negated | hi_asserted | hi_asserted | "10" | hi_negated | 1 | "1000" | '1' |
