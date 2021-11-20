# Synopsis

A counter with a given width.

## Parameters

|Name|Type|Default|Description|
|---|---|---|---|
|width|integer|32|The width of the value|

# Ports

## Control signals

|Name|Direction|Type|Description|
|---|---|---|---|
|rst|in|hi|asynchronous reset : value is reset to «zero»|
|clk|in|hi|clock : on leading edge, the state is updated|
|cs|in|hi|chip select : when asserted at leading clock edge, internal counter is running|
|oe|in|hi|output enable : when asserted at leading clock edge, the output is updated|

## Input signals

_None_

## Output signals

_Outputs are updated only when `oe` or `rst` are asserted._

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|vc(width - 1 downto 0)|the value of the counter|
|q_clk|out|hi|Pulse signaling an update from the output|

## Test bench

_When `rst` is asserted, the expected value is tested without clock pulse_

## Constant values

* `width := 3`

## Test descriptors

| rst | oe | cs | q | q_clk |
|---|---|---|---|---|
| hi_asserted | hi_negated | hi_negated | "000" | '0' |
| hi_negated | hi_asserted | hi_asserted | "001" | '1' |
| hi_negated | hi_asserted | hi_asserted | "010" | '1' |
| hi_negated | hi_asserted | hi_asserted | "011" | '1' |
| hi_negated | hi_negated |  hi_asserted | "011" | '0' |
| hi_negated | hi_negated |  hi_asserted | "011" | '0' |
| hi_negated | hi_asserted | hi_negated |  "101" | '1' |
| hi_negated | hi_asserted | hi_negated |  "101" | '0' |
| hi_negated | hi_asserted | hi_asserted | "110" | '1' |
| hi_negated | hi_asserted | hi_asserted | "111" | '1' |
| hi_negated | hi_asserted | hi_asserted | "000" | '1' |
| hi_negated | hi_asserted | hi_asserted | "001" | '1' |
