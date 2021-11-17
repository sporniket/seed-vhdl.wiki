Unless stated otherwise, the design of entities will abide to the following principles :

* **Input ports are active high logic.** The models are freed from physical consideration that makes active low logic easier or desirable. 
* **Output ports are active high logic, most of the time.** Unless one output port is the negated version of another output port (e.g. `q <= int_signal ; q <= not int_signal`).
* **No bidirectionnal port, no three-state.** Such port are reserved to write the interface between the physical ports from the CPLD/FPGA and the entities inside.
* **Entities will at least have the following input control signals** : `rst`, `clk`, `cs`, `oe`
  * `rst` : the asynchronous reset signal. When it is asserted, the internal logic **MUST** be set to a known initial state «_zero_», and the output ports **MUST** be updated accordingly.
  * `clk` : the clocking signal. When `rst` is negated, the entity logic is performed at the leading edge of `clk`.
  * `cs` : **C**hip **S**elected. When asserted at the leading edge of `clk`, the input data and signals are loaded (_"latched"_) into the internal logic.
  * `oe` : **O**utput **E**nabled. When asserted at the leading edge of `clk`, the output signals are updated from the internal logic.
* _When the entity has input data_, **the input data ports will be named `x1`, `x2`,... by default. For a single input data port, it is named `x`.** Another naming scheme would be `x_yyy`, where `yyy` describe a little bit more the input port, e.g. `x_strobe` is a signal that indicates that the input `x_value` is ready.
* _When the entity has output data_ :
  * **The output data ports will be named `q1`, `q2`,... by default. For a single output data port, it is named `q`.** Another naming scheme would be `q_yyy` where `yyy` describe a little bit more the output port, e.g. `q_bar` for the data port that is the negated value of `q`.
  * **There will be an output port named `q_clk`**. `q_clk` is a pulse signaling an update from the output. `q_clk` is negated when `rst` or at the trailing edge of `clk`, without respect to `oe`. `q_clk` is asserted at the leading edge of `clk` when and only when `cs` and `oe` are asserted.
