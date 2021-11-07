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