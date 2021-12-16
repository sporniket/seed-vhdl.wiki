# Synopsis

Reproduce the input signal with a bit of delay. The behaviour is asynchronous (combinatorial), with an asynchronous reset.

# Ports

## Control signals

|Name|Direction|Type|Description|
|---|---|---|---|
|rst|in|hi|asynchronous reset : value is reset to «zero»|


## Input signals

|Name|Direction|Type|Description|
|---|---|---|---|
|x|in|hi|the input signal to reproduce|


## Output signals

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|hi|the reproduction of the input signal|


## Test bench

_No clock pulse, the setup time and hold time is implied to be 2 ns_

## Test descriptors

| rst | x | q |
|---|---|---|
| hi_asserted | '1' | '0' |
| hi_asserted | '0' | '0' |
| hi_negated | '1' | '1' |
| hi_negated | '0' | '0' |
