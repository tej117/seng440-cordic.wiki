# CORDIC Vectoring

CORDIC vectoring causes the **output x** to be scaled by a constant _≈ 1.64676 (Gain)_. So if input is normalized, than the **output x** is larger by _≈ 1.6x_. Additionally, for an input vector of **[1,1]**, the length is _√2 ≈ 1.4_.

Therefore, the Max output magnitude _≈ 1.6 * 1.4 = 2.24_. Because of this, we must be able to represent the values > 2, which means we need at least 2 integer bits for our fixed point representation.

Since the vectors are being stored in `int16_t`, it should have a format of **Q2.13**. 2 bits for the integer and 13 bits for the fractional. But since the outputs requires this, not the inputs, our code handles inputs of **Q1.14** and **Q0.15** with the output scaled to **Q2.13**.

### Summary

The CORDIC algorithm introduces an internal gain (~1.6467), and combined with typical input vectors like [1,1], the output can reach values > 2. To safely represent this in fixed-point math, we use the Q2.13 format — allocating 2 bits for the integer part and 13 bits for fractional precision. All intermediate computations and constants are scaled accordingly, and inputs/outputs are converted with 1 << 13.