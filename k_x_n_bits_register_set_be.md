> Work in progress !!

# Synopsis

A set of k registers, each register can store a n-bits value.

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

_Input are used only when `cs` is asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|x_select|in|natural range 0 to register_count - 1|select the register to use|
|x_strobe|in|hi|data strobe, asserted to load `x_value` into the selected register|
|x_value|in|vc(register_width - 1 downto 0)|the value to load into the selected register|


## Output signals

_Output are updated only when `oe` or `rst` are asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|vc(register_width - 1 downto 0)|the value of the selected register|

## Test bench

_When `rst` is asserted, the expected value is tested without clock pulse_

> TO BE DONE

## Constant values

* `slice_count := 5`
* `slice_width := 2`

## Test descriptors

| rst | oe | cs | x | q | q_bar | q_strobe |
|---|---|---|---|---|---|---|
| hi_asserted | hi_negated | hi_negated | "11" | "0000000000" | "1111111111" | '0' |
| hi_negated | hi_asserted | hi_negated | "11" | "0000000000" | "1111111111" | '0' |
| hi_negated | hi_asserted | hi_asserted | "10" | "0000000010" | "1111111101" | '0' |
| hi_negated | hi_asserted | hi_asserted | "01" | "0000001001" | "1111110110" | '0' |
| hi_negated | hi_asserted | hi_asserted | "10" | "0000100110" | "1111011001" | '0' |
| hi_negated | hi_negated | hi_asserted | "10" | "0000100110" | "1111011001" | '0' |
| hi_negated | hi_asserted | hi_negated | "01" | "0010011010" | "1101100101" | '0' |
| hi_negated | hi_asserted | hi_asserted | "10" | "1001101010" | "0110010101" | '1' |
| hi_negated | hi_asserted | hi_asserted | "00" | "0110101000" | "1001010111" | '0' |
