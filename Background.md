## Background

### Theory and Motivation

Many embedded applications, such as wireless communication systems and signal processing, require the use of trigonometric or transcendental functions like sine, cosine, arctangent, and square roots. Traditionally, these are computed using mathematical series expansions like Taylor series:

sin(x) = x − x³/3! + x⁵/5! − ... <br>
cos(x) = 1 − x²/2! + x⁴/4! − ... <br>
tan⁻¹(x) = x − x³/3 + x⁵/5 − ... <br>


Although accurate, Taylor series are computationally expensive to implement in embedded systems. They require floating-point arithmetic, multiplication, division, and factorial computation—all of which are inefficient or unavailable in many low-resource environments.

This motivates the use of the CORDIC algorithm, which provides a highly efficient, hardware-friendly alternative for evaluating these functions using only simple operations.


### What is CORDIC?

CORDIC (COordinate Rotation Digital Computer) is a powerful, iterative algorithm widely used for efficiently computing a variety of mathematical functions including trigonometric functions (such as sine and cosine), hyperbolic functions, exponentials, logarithms, and square roots. It was originally developed in the 1950s to perform complex mathematical operations using only simple arithmetic, making it especially useful for systems with limited computational resources like embedded processors and hardware accelerators.

At its core, CORDIC is based on the geometric concept of rotating a vector in a two-dimensional plane. The algorithm starts with an initial vector—typically at coordinates \((1,0)\)—and iteratively rotates this vector toward a target angle. Each rotation is performed by a small, predefined angle whose tangent is a negative or positive power of two (e.g., \(\arctan(2^{-i})\) for iteration \(i\)).

Because the tangent values are powers of two, multiplications by these tangents can be replaced by simple bit-shift operations, which are far more efficient in digital hardware than general multiplication or division. Each iteration chooses the direction of rotation (clockwise or counterclockwise) based on whether the current accumulated angle is less than or greater than the target angle, reducing the angular error step by step.

Mathematically, each iteration updates the vector coordinates \((x_i, y_i)\) and the cumulative rotation angle \(z_i\) as follows:

x_{i+1} = x_i - d_i . y_i . 2^{-i} <br>
y_{i+1} = y_i + d_i . x_i . 2^{-i} <br>
z_{i+1} = z_i - d_i . arctan(2^{-i}) <br>

where (d_i = +- 1) determines the rotation direction at each step.

After a predefined number of iterations, the resulting vector coordinates approximate the rotated vector corresponding to the target angle. Specifically, the (x) and (y) values approximate (cos(theta)) and (sin(theta)), respectively, where (theta) is the target angle. However, due to the nature of the micro-rotations, the vector length scales by a constant factor known as the **CORDIC gain**, which must be compensated for by multiplying the result by the inverse of this gain.

An important aspect of CORDIC is that it operates in different modes, each tailored to specific types of computations. In rotation mode, the algorithm starts with an initial vector (commonly (1,0)) and rotates it toward a given target angle. This mode is primarily used to calculate sine and cosine values of an angle. Conversely, vectoring mode takes an arbitrary input vector and rotates it toward the x-axis, effectively calculating the vector's magnitude and phase angle. This mode is useful for applications such as polar-to-Cartesian conversion and magnitude-phase detection.

### Important Aspects to Know

1. **Efficiency Without Multiplication or Division:**  
   CORDIC’s primary advantage is eliminating the need for multiplication and division, which are computationally expensive on many hardware platforms. Instead, it uses only shifts, adds, and subtracts, which are faster and require less hardware complexity.

2. **Fixed-Angle Lookup Table:**  
   The angles used for micro-rotations are fixed and stored in a small lookup table of \(\arctan(2^{-i})\) values. This small memory footprint is another advantage in embedded or resource-constrained systems.

3. **Iterative Approximation:**  
   The algorithm improves accuracy incrementally, with each iteration refining the approximation. More iterations mean higher precision but also longer computation time.

4. **CORDIC Gain Correction:**  
   Each micro-rotation slightly scales the vector, and after all iterations, the total gain accumulates to a constant value \(K\). This gain is well-known and can be precomputed. To obtain correct trigonometric values, the final vector must be scaled by the inverse of this gain.

5. **Flexibility:**  
   Besides trigonometric functions, CORDIC can be adapted to compute hyperbolic functions, exponentials, logarithms, and square roots with modifications in the rotation rules and initialization.

### Potential Challenges and Dangers

1. **Range Restrictions and Angle Wrapping:**  
   The basic CORDIC rotation mode naturally computes angles only within a limited range (usually \(-90^\circ\) to \(90^\circ\) or \(-\pi/2\) to \(\pi/2\)). Input angles outside this range must be preprocessed (e.g., by using angle normalization or symmetry properties of trig functions) to bring them into the valid range, or postprocessed to reconstruct the correct result. Failure to handle this properly leads to incorrect outputs.

2. **Precision vs. Performance Trade-off:**  
   The accuracy of CORDIC depends on the number of iterations performed. Too few iterations yield low precision; too many increase computation time and power consumption. Selecting the optimal number of iterations depends on application requirements.

3. **Scaling Factor (CORDIC Gain):**  
   Neglecting to correct for the CORDIC gain results in outputs that are scaled versions of the true values, which can cause significant errors in downstream calculations.

4. **Fixed-Point Arithmetic Considerations:**  
   Implementations on fixed-point hardware must carefully manage bit-widths to avoid overflow or underflow. Incorrect scaling or insufficient precision can introduce rounding errors or limit accuracy.

5. **Latency and Throughput:**  
   Although CORDIC avoids multiplications, the iterative nature means computations take multiple clock cycles, which may be slower than parallel multiplier-based methods if those are available.

6. **Complexity of Implementing Non-Trigonometric Functions:**  
   While CORDIC is versatile, adapting it to non-trigonometric functions like logarithms or exponentials requires algorithmic adjustments and more complex control logic.

### Limitations

- **Limited Range Without Preprocessing:**  
  Direct CORDIC implementations cannot handle arbitrary input angles without additional logic.

- **Iterative Process Can Be Slower for High Precision:**  
  Achieving very high precision requires many iterations, which may not be suitable for high-speed applications.

- **Not Optimal for Platforms with Fast Multipliers:**  
  On modern processors with efficient hardware multipliers, CORDIC might be less efficient compared to direct floating-point operations.

- **Scaling Correction Overhead:**  
  Applying the gain correction requires either an additional multiplication step or a pre-scaling, somewhat offsetting the multiplication avoidance advantage.

- **Implementation Complexity for Some Functions:**  
  Functions beyond basic trigonometry often require more complicated algorithmic modifications.
