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

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|vc(width - 1 downto 0)|the value of the counter|

## Test bench

_When `rst` is asserted, the expected value is tested without clock pulse_

> TODO FROM HERE

## Constant values

* `channel_count := 2`
* `channel_width := 2`

## Test descriptors

| rst | oe | cs | q |
|---|---|---|---|
| hi_asserted | hi_negated | hi_negated | "10" | hi_asserted | 0 | "0000" |
| hi_asserted | hi_negated | hi_negated | "10" | hi_asserted | 1 | "0000" |
| hi_negated | hi_asserted | hi_negated | "10" | hi_asserted | 1 | "0000" |
| hi_negated | hi_asserted | hi_negated | "01" | hi_asserted | 0 | "0000" |
| hi_negated | hi_asserted | hi_asserted | "01" | hi_asserted | 0 | "0001" |
| hi_negated | hi_asserted | hi_asserted | "10" | hi_asserted | 1 | "1001" |
| hi_negated | hi_asserted | hi_negated | "11" | hi_asserted | 0 | "1001" |
| hi_negated | hi_negated | hi_asserted | "11" | hi_asserted | 0 | "1001" |
| hi_negated | hi_negated | hi_asserted | "00" | hi_asserted | 1 | "1001" |
| hi_negated | hi_asserted | hi_negated | "10" | hi_asserted | 0 | "0011" |
| hi_negated | hi_asserted | hi_asserted | "10" | hi_negated | 1 | "1000" |
