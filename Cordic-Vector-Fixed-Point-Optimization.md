# Workflow for Benchmarking

To evaluate different optimization strategies for our fixed-point CORDIC implementation, this was the process:

## Benchmarking Options in the Makefile

The Makefile allows building the benchmarking code in two ways:

- **Optimized Benchmark**: Uses the default C compiler optimization level (`-O2`)
- **Unoptimized Benchmark**: Uses no compiler optimization (`-O0`), useful for analyzing raw code performance and instruction behavior

## Workflow Steps

1. **Apply a Code Optimization**  
   Modify `cordic_v_fixed_point.c` to improve performance (e.g., reduce branching, minimize memory access, use arithmetic tricks, etc.)

2. **Compile Benchmark (Unoptimized)**  
   Use `-O0` when building the benchmark to observe the *raw performance* of the updated code, without compiler help.

3. **Run Benchmark on Raspberry Pi 4B**  
   Execute the benchmark binary and collect performance data from `cordic_benchmark_results.csv`.

4. **Compare Results**  
   - Compare the runtime of your modified version against the previous baseline  
   - Also compare the optimized vs unoptimized builds to understand how much the compiler is helping

5. **Analyze and Adjust**  
   Use the performance data and optionally view the assembly output (`gcc -S -fverbose-asm`) to understand where bottlenecks or inefficiencies lie. Then iterate.

# Optimization Tricks Attempted

Many optimization tricks were attempted to improve on the baseline. 

- **BASELINE Benchmark Test: 0.000257 ms**

Refer to the following links which discuss each optimization trick attempted and how it compared to BASELINE Benchmark:

- [Registers](registers)
- [Registers & No Branching](registers%20&%20no%20branching)
- [Graft](graft)
- [Partial Unrolling](partial-unrolling)
- [Software Pipelining](software-pipelining)
- [Software Pipelining Decrement](software-pipelining-decrement)

## Curious Observations

### Registers

The Armv8-a has **31 general purpose registers**. But not all are freely available in user code. Many are reserved for function calls, return values or stack/frame pointers.

In practice, the compiler uses registers not only for declared variables but also for:
- Loop counters and branch logic
- Intermediate computation results
- Constant values or table lookups
- Stack management

This means that even small function can experience register pressure, leading to spilling, such that variables get temporarily saved in stack.

So while using registers is generally faster than stack access (less instructions), it's not always possible to keep all temporary values in registers.

---

_Note: The Baseline Code is given below._

# Baseline Code
```
#include <stdio.h>
#include <stdint.h>

#include "cordic.h"

const int16_t cordic_z_table[15] = { 6433, 3218, 1634, 820, 410, 205, 102, 51, 26, 13, 6, 3, 1, 1, 0};

#define CORDIC_NUM_ITERATIONS 15 // 15 iterations are needed

void cordic_v_fixed_point(int32_t *p_x, int32_t *p_y, int32_t *p_z)
{
    int32_t x_temp_1, y_temp_1, z_temp;
    int32_t x_temp_2, y_temp_2;

    register i;
    x_temp_1 = *p_x;
    y_temp_1 = *p_y;
    z_temp = 0;

    for( i=0; i<CORDIC_NUM_ITERATIONS; i++) 
    { 
	    if( y_temp_1 > 0) 
        {
	        x_temp_2 = x_temp_1 + (y_temp_1 >> i);
	        y_temp_2 = y_temp_1 - (x_temp_1 >> i);
	        z_temp += cordic_z_table[i];
        }
        else 
        {
	        x_temp_2 = x_temp_1 - (y_temp_1 >> i);
	        y_temp_2 = y_temp_1 + (x_temp_1 >> i);
	        z_temp -= cordic_z_table[i];
        }
        
        x_temp_1 = x_temp_2;
        y_temp_1 = y_temp_2;
    }
    
    *p_x = x_temp_1;
    *p_y = y_temp_1;
    *p_z = z_temp;
}
```

# Assembly Analysis

To get the assembly output, did the following command:
`gcc -S -O0 -fverbose-asm -o cordic_v_fixed_point.s src/cordic_v_fixed_point.c -Iinclude -lm`

- Branching instructions due to looping.
- Branching instructions due to if-else block.
- STR and LDR (storing and loading instructions), stack storage of temp variables.

Overall, pretty optimized for all other instructions. 