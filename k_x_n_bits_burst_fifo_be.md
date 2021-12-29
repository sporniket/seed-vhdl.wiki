> DRAFT

# Synopsis

First In First Out buffer, that can be written and read by burst of values. The burst size for read and for write operations may be differents. Read and write operation have a separate clock.

## Parameters

|Name|Type|Default|Description|
|---|---|---|---|
|width|integer|32|The width of the buffered values|
|depth|positive|8|The maximum number of values that can be buffered|
|depth_burst_read|positive|4|The number of values that may be read in a burst|
|depth_burst_write|positive|4|The number of values that may be written in a burst|

# Ports

## Control signals

|Name|Direction|Type|Description|
|---|---|---|---|
|rst|in|hi|asynchronous reset : the buffer is filled with 0|
|clk_read|in|hi|clock for read operation: on leading edge, the next value is output|
|clk_write|in|hi|clock for write operation: on leading edge, the input value is buffered|
|cs_read|in|hi|chip select : when asserted at leading clock edge, the next buffered data is output|
|cs_write|in|hi|chip select : when asserted at leading clock edge, the input data is buffered|

>HERE

## Input signals

_Inputs are used only when `cs` is asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|x|in|vc(width - 1 downto 0)|the next value to buffer|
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
