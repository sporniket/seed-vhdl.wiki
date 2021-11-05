Unless stated otherwise, the design of entities will abide to the following principles :

* **Input port are active high logic.** The models are freed from physical consideration that makes active low logic easier or desirable.
* **Entities will at least have the following input control signals** : `rst`, `clk`, `cs`, `oe`
  * `rst` : the asynchronous reset signal. When it is asserted, the internal logic **MUST** be set to a known initial state «_zero_», and the output ports **MUST** be updated accordingly.
  * `clk` : the clocking signal. When `rst` is negated, the entity logic is performed at the leading edge of `clk`.
  * `cs` : **C**hip **S**elected. When asserted at the leading edge of `clk`, the input data and signals are loaded into the internal logic.
  * `oe` : **O**utput **E**nabled. When asserted at the leading edge of `clk`, the output signals are updated from the internal logic.
* _When the entity has input data_, **the input data ports will be named `x1`, `x2`,... by default. For a single input data port, it is named `x`.** _Unless there is a more fitting functionnal name_, e.g. `ds` for «_Data Strobe_» for an input port signaling that others input data ports are ready. Another naming scheme would be `x_yyy`, where `yyy` describe a little bit more the input port, e.g. ...(TODO).
* _When the entity has output data_, **the output data ports will be named `q1`, `q2`,... by default. For a single output data port, it is named `q`.** _Unless there is a more fitting functionnal name_, e.g. ... (TODO). Another naming scheme would be `q_yyy` where `yyy` describe a little bit more the output port, e.g. `q_bar` for the data port that is the negated value of `q`.