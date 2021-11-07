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

_Input are used only when `cs` is asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|x|in|vc(slice_width - 1 downto 0)|a slice of the full data|

## Output signals

_Output are updated only when `oe` or `rst` are asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|vc(slice_count * slice_width - 1 downto 0)|the value being deserialized|
|q_bar|out|vc(slice_count * slice_width - 1 downto 0)|the negated value of `q`|
|q_ack|out|hi|'ACKnowledge', asserted the LSS (Least Significant Slice) has been joined, meaning that `q` holds the final result|

## Test bench

_When `rst` is asserted, the expected value is tested without clock pulse_