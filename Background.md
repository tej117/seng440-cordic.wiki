## Background

### Theory and Motivation

Many embedded applications, such as wireless communication systems and signal processing, require the use of trigonometric or transcendental functions like sine, cosine, arctangent, and square roots. Traditionally, these are computed using mathematical series expansions like Taylor series:

sin(x) = x − x³/3! + x⁵/5! − ... <br>
cos(x) = 1 − x²/2! + x⁴/4! − ... <br>
tan⁻¹(x) = x − x³/3 + x⁵/5 − ... <br>


Although accurate, Taylor series are computationally expensive to implement in embedded systems. They require floating-point arithmetic, multiplication, division, and factorial computation—all of which are inefficient or unavailable in many low-resource environments.

This motivates the use of the CORDIC algorithm, which provides a highly efficient, hardware-friendly alternative for evaluating these functions using only simple operations.


### What is CORDIC?

**CORDIC** (COordinate Rotation DIgital Computer) is an iterative algorithm that computes trigonometric, hyperbolic, and other transcendental functions using only addition, subtraction, bit shifts, and table lookups. It avoids multiplication and division entirely.

CORDIC performs a sequence of 2D vector rotations by known angles whose tangents are powers of two (i.e., `tan(θ) = 2⁻ⁱ`). This enables the rotations to be implemented using only bit shifts and additions/subtractions.

Each iteration uses the following recurrence relations: <br>
x[i+1] = x[i] - σ[i] · y[i] · 2⁻ⁱ <br>
y[i+1] = y[i] + σ[i] · x[i] · 2⁻ⁱ <br>
z[i+1] = z[i] - σ[i] · arctan(2⁻ⁱ) <br>


- `σ[i]` is ±1, depending on the sign of the current angle error `z[i]`
- `arctan(2⁻ⁱ)` values are precomputed and stored in a small lookup table

---

### Modes of Operation

CORDIC has two main modes, depending on the desired function:

#### 1. Rotation Mode

- **Purpose**: Compute `sin(θ)` and `cos(θ)`
- **Input**: Target angle `z₀`, and vector `[1, 0]`
- **Output**: Scaled sine and cosine values

After `n` iterations, the output vector is: <br>

x ≈ K · cos(z₀) <br>
y ≈ K · sin(z₀) <br>

where `K` is a constant gain factor: <br> 
K = ∏₀ⁿ⁻¹ 1 / √(1 + 2⁻²ⁱ) ≈ 0.607252935 <br>


To get true values of sine and cosine, the result must be scaled by `1/K ≈ 1.647`.

#### 2. Vectoring Mode

- **Purpose**: Compute `arctangent(y/x)` and vector magnitude
- **Input**: Arbitrary vector `[x₀, y₀]`
- **Output**: Scaled magnitude `K·√(x² + y²)` and angle `arctan(y/x)`

The vector is rotated toward the x-axis until the y component is minimized (approaches 0). The cumulative rotation angle gives `arctan(y/x)`.

---

### Angle Lookup Table

CORDIC uses a fixed lookup table of `arctan(2⁻ⁱ)` values. Example entries (in degrees): <br>

i = 0 → 45.000° <br>
i = 1 → 26.565° <br>
i = 2 → 14.036° <br>
i = 3 → 7.125°. <br>
... <br>
i = 14 → ~0.06°. <br>


These values are used in `z[i+1] = z[i] - σ[i] · θ[i]`, and only need to be computed once.

---

### Numerical Properties

- **Precision**: Each iteration adds ~1 bit of accuracy. 12 iterations → ~12-bit accuracy.
- **Gain**: Final output is scaled by a known gain `K`. Correction required.
- **Bit Width Considerations**:  
  If inputs like `[1, 1]` are rotated, the magnitude becomes:
  
√2 × 1/K ≈ 1.414 × 1.647 ≈ 2.33 <br>


This means at least **2 integer bits** are required in fixed-point representation. If using **Q0.9** for inputs, intermediate values should use **Q2.13**.

- **Convergence Range**:
- **Rotation mode**: Angles in `[-π/2, π/2]`
- **Vectoring mode**: Requires `x ≥ 0`

---

### Key Implementation Considerations

#### What is Important to Know

- **Gain Correction is Mandatory**: Final result must be scaled by `1/K ≈ 1.647` to get accurate trigonometric values.
- **Use Enough Iterations**: ~1 bit of precision per iteration. Choose based on target accuracy.
- **Watch Bit Widths**: Plan bit widths to avoid overflow—Q2.13 is common for 16-bit fixed-point systems.
- **Two Modes with Specific Use Cases**:
- Rotation mode → for `sin(θ)` and `cos(θ)`
- Vectoring mode → for `arctan()` and vector magnitude
- **Lookup Table is Essential**: Only 15–16 entries needed for most applications.

---

#### Dangers and Pitfalls

- **Forgetting to Apply Gain Correction** → Inaccurate output
- **Fixed-point Overflow** → Especially if input range isn't scaled down or intermediate values don't allow for growth
- **Limited Angle Support in Rotation Mode** → Only accurate for ±90°
- **Undefined Output for Zero Vector** → Must handle `[x=0, y=0]` separately
- **Low Iteration Count = Poor Accuracy** → Especially for small angle approximations
- **Branching Inside Loops** → Can lead to performance hits due to pipeline stalls in software (e.g., use `CSEL` in ARM assembly)

---

#### Limitations

- **Scaling Step Reintroduces Multiplication**: Some implementations still need a multiply at the end.
- **Not Ideal for Angles Outside ±π/2**: Needs preprocessing for quadrant correction.
- **More Iterations = More Latency**: Particularly on microcontrollers without loop unrolling or pipelining.
- **Instruction Cache and Register Pressure**: Fully unrolling loops or storing many intermediate values may increase memory usage or slow performance.

---


