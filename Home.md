Welcome to the seed-vhdl wiki!

[[design principles of entities ports]]

# List of entities

Entities are grouped by _level of dependencies_ : an entity of level _N_ requires at least one entity of level _N - 1_.

## Level 0 entities

* [[single_bit_echo]]

## Level 1 entities

* [[k_channels_x_n_bits_demuxer_be]]
* [[k_channels_x_n_bits_muxer_be]]
* [[k_x_n_bits_register_set_be]]
* [[n_bits_counter_be]]
* [[n_x_m_bits_joiner_be_msb]]
* [[n_x_m_bits_slicer_be_msb]]

## Level 2 entities
* [[n_bits_buffer_be]]
* [[n_bits_deserializer_be_msb]]
* [[n_bits_serializer_be_msb]]

# List of packages

A package is a collection of helpers related togethers : types, constants, functions, procedures.

* [[Package core]]
* [[Package test]]

# TODO

* [[n_bits_alu_integer_arithmetic_adder_be]]
* [[n_bits_alu_integer_logic_be]]
* [[n_bits_alu_integer_bit_be]]
* [[n_bits_alu_integer_bitfield_be]]
* [[k_x_n_bits_burst_fifo_be]]

## Entities

## Packages

* [[Package alu]] : helpers to implement arithmetic logic units (ALU).