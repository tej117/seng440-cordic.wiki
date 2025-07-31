# Assembly Analysis

## Partial Loop Unrolling

An attempt was made to partially unroll the `for` loop in the original baseline code. A few pieces need to be adjusted to unroll the loop.

```
y_shift = y_temp_1 >> (CORDIC_NUM_ITERATIONS - 1);
x_shift = x_temp_1 >> (CORDIC_NUM_ITERATIONS - 1);
z_angle = cordic_z_table[CORDIC_NUM_ITERATIONS - 1];
```

Pre-loading it at the start, prior to the loop.

```
    for (i = CORDIC_NUM_ITERATIONS - 2; i >= 1; i -= 2)
    {
        // First iteration (i)
        if (y_temp_1 > 0)
        {
            x_temp_1 = x_temp_1 + y_shift;
            y_temp_1 = y_temp_1 - x_shift;
            z_temp   = z_temp + z_angle;
        }
        else
        {
            x_temp_1 = x_temp_1 - y_shift;
            y_temp_1 = y_temp_1 + x_shift;
            z_temp   = z_temp - z_angle;
        }
        
        // Prepare values for next iteration (i-1)
        y_shift = y_temp_1 >> (i - 1);
        x_shift = x_temp_1 >> (i - 1);
        z_angle = cordic_z_table[i - 1];
        
        // Second iteration (i-1)
        if (y_temp_1 > 0)
        {
            x_temp_1 = x_temp_1 + y_shift;
            y_temp_1 = y_temp_1 - x_shift;
            z_temp   = z_temp + z_angle;
        }
        else
        {
            x_temp_1 = x_temp_1 - y_shift;
            y_temp_1 = y_temp_1 + x_shift;
            z_temp   = z_temp - z_angle;
        }
        
        // Prepare values for next loop iteration (i-2)
        if (i - 2 >= 0)
        {
            y_shift = y_temp_1 >> (i - 2);
            x_shift = x_temp_1 >> (i - 2);
            z_angle = cordic_z_table[i - 2];
        }
    }
```

The `for` loop is going through 2 iterations.

```
    if (i == 0)
    {
        if (y_temp_1 > 0)
        {
            x_temp_1 = x_temp_1 + y_shift;
            y_temp_1 = y_temp_1 - x_shift;
            z_temp   = z_temp + z_angle;
        }
        else
        {
            x_temp_1 = x_temp_1 - y_shift;
            y_temp_1 = y_temp_1 + x_shift;
            z_temp   = z_temp - z_angle;
        }
    }
```

And lastly, this performs the last iteration after the `for` loop. That is because our number of iterations is an odd number (15) so it cannot be completed in the original `for` loop.

## Results of Changes

Compared to the baseline benchmark, the performance was:
- **0.000271 ms**

This was slightly worse than baseline. Many reasons could be the cause. When looking at the assembly, there are more branch instructions (two-three per loop) which may offset the benefits of switching over to unrolling. Maybe with the potential of removing branching (through bitwise math), the time would improve. 

Additionally, this code includes three more registers, which may increase the register pressure, leading to potential stack spills. Through very brief testing, it seems that when we remove the registers and introduce the variables as `int32_t`, the time gets slightly better, though still worse than baseline:

- **0.000266 ms**

However, since we are already aware that Grafting (completing unrolling) has high performance, this technique is not worth exploring further at this time.