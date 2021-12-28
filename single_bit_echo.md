# Synopsis

Reproduces the input signal with a bit of delay. The initial output is '0'.

# Ports

## Control signals

_no control signal_

## Input signals

|Name|Direction|Type|Description|
|---|---|---|---|
|x|in|hi|the input signal to reproduce|


## Output signals

|Name|Direction|Type|Description|
|---|---|---|---|
|q|out|hi|the reproduction of the input signal|


## Test bench

_No clock pulse, the delay between the input and output is 1 ns_

## Test descriptors

| x | q_before | q_after |
|---|---|---|
| '1' | '0' | '1' |
| '1' | '1' | '1' |
| '0' | '1' | '0' |
| '0' | '0' | '0' |
