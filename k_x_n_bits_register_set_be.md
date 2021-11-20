# Synopsis

A set of _K_ registers, each register can store a _N_-bits value. When _K = 1_, this is a buffer.

## Parameters

|Name|Type|Default|Description|
|---|---|---|---|
|register_count|positive|8|The number of registers, better with powers of 2 (1,2,4,8,...)|
|register_width|integer|32|The width of each register|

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
|x_select|in|natural range 0 to register_count - 1|select the register to use|
|x_strobe|in|hi|data strobe, asserted to load `x_value` into the selected register|
|x_value|in|vc(register_width - 1 downto 0)|the value to load into the selected register|


## Output signals

_Outputs are updated only when `oe` or `rst` are asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|vc(register_width - 1 downto 0)|the value of the selected register|
|q_clk|out|hi|Pulse signaling an update from the output|

## Test bench

_When `rst` is asserted, the expected value is tested without clock pulse_

## Constant values

* `register_count := 2`
* `register_width := 2`

## Test descriptors

| rst | oe | cs | x_select | x_strobe | x_value | q | q_clk |
|---|---|---|---|---|---|---|---|
| hi_asserted | hi_negated | hi_negated | 0 | hi_negated | "11" | "00" | '0' |
| hi_negated | hi_asserted | hi_asserted | 0 | hi_negated | "11" | "00" | '1' |
| hi_negated | hi_asserted | hi_asserted | 1 | hi_negated | "11" | "00" | '1' |
| hi_negated | hi_asserted | hi_asserted | 0 | hi_asserted | "01" | "01" | '1' |
| hi_negated | hi_negated | hi_asserted | 1 | hi_asserted | "10" | "01" | '0' |
| hi_negated | hi_asserted | hi_negated | 1 | hi_negated | "11" | "10" | '1' |
| hi_negated | hi_asserted | hi_asserted | 0 | hi_negated | "11" | "01" | '1' |
| hi_negated | hi_asserted | hi_negated | 1 | hi_negated | "11" | "01" | '0' |
| hi_negated | hi_asserted | hi_asserted | 1 | hi_negated | "11" | "10" | '1' |
