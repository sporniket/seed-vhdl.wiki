# Synopsis

A data buffer.

## Requires

* [[k_x_n_bits_register_set_be]]

## Parameters

|Name|Type|Default|Description|
|---|---|---|---|
|width|integer|32|The width of the buffered value|

# Ports

## Control signals

|Name|Direction|Type|Description|
|---|---|---|---|
|rst|in|hi|asynchronous reset : value is reset to «zero»|
|clk|in|hi|clock : on leading edge, the state is updated|
|cs|in|hi|chip select : when asserted at leading clock edge, input data is loaded|
|oe|in|hi|output enable : when asserted at leading clock edge, the output is updated|

## Input signals

_Inputs are used only when `cs` is asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|x|in|vc(width - 1 downto 0)|data to buffer|

## Output signals

_Outputs are updated only when `oe` or `rst` are asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|vc(width - 1 downto 0)|the buffered data|
|q_clk|out|hi|Pulse signaling an update from the output|

## Test bench

_When `rst` is asserted, the expected value is tested without clock pulse_

## Constant values

* `width := 5`

## Test descriptors

| rst | oe | cs | d | q | q_clk |
|---|---|---|---|---|---|
| hi_asserted | hi_negated | hi_negated | "11111" | "00000" | '0' |
| hi_negated | hi_asserted | hi_asserted | "11111" | "11111" | '1' |
| hi_negated | hi_asserted | hi_asserted | "10101" | "10101" | '1' |
| hi_negated | hi_negated |  hi_asserted | "01010" | "10101" | '0' |
| hi_negated | hi_asserted | hi_negated |  "11011" | "01010" | '1' |
| hi_negated | hi_asserted | hi_asserted | "00011" | "00011" | '1' |
