# Synopsis

Muxer that outputs a n-bits value selected among k values.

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
|x|in|vc(channel_count * channel_width - 1 downto 0)|The concatenation of the k channels `x(k-1) & ... & x(0)`|
|x_sel|in|natural range 0 to channel_count - 1|The channel to select|


## Output signals

_Outputs are updated only when `oe` or `rst` are asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|vc(channel_width - 1 downto 0)|the value from the selected channel|
|q_clk|out|hi|Pulse signaling an update from the output|

## Test bench

_When `rst` is asserted, the expected value is tested without clock pulse_

## Constant values

* `channel_count := 2`
* `channel_width := 2`

## Test descriptors

| rst | oe | cs | x  | x_sel | q | q_clk |
|---|---|---|---|---|---|---|
| hi_asserted | hi_negated | hi_negated | "1001" | 0 | "00" | '0' |
| hi_asserted | hi_negated | hi_negated | "1001" | 1 | "00" | '0' |
| hi_negated | hi_asserted | hi_negated | "1001" | 1 | "00" | '0' |
| hi_negated | hi_asserted | hi_negated | "1001" | 0 | "00" | '0' |
| hi_negated | hi_asserted | hi_asserted | "1001" | 0 | "01" | '1' |
| hi_negated | hi_asserted | hi_asserted | "1001" | 1 | "10" | '1' |
| hi_negated | hi_asserted | hi_negated | "1001" | 0 | "10" | '0' |
| hi_negated | hi_negated | hi_asserted | "0110" | 0 | "10" | '0' |
| hi_negated | hi_negated | hi_asserted | "0110" | 1 | "10" | '0' |
| hi_negated | hi_asserted | hi_negated | "1111" | 0 | "01" | '1' |
