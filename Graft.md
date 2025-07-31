# Assembly Analysis

## Complete Removal of For Loop
The original `for` loop got unrolled completely. Each iteration is a replication of the others. The code snippet below shows the first two iterations, and the pattern gets repeated for all 15 iterations.

```
   x_temp_1 = *p_x;
    y_temp_1 = *p_y;
    z_temp = 0;

   // Iteration 1
    if( y_temp_1 > 0) 
        {
            x_temp_2 = x_temp_1 + (y_temp_1 >> 1);
            y_temp_2 = y_temp_1 - (x_temp_1 >> 1);
            z_temp += cordic_z_table[1];
        }
        else 
        {
            x_temp_2 = x_temp_1 - (y_temp_1 >> 1);
            y_temp_2 = y_temp_1 + (x_temp_1 >> 1);
            z_temp -= cordic_z_table[1];
        }
        
    x_temp_1 = x_temp_2;
    y_temp_1 = y_temp_2;

    // Iteration 2
    if( y_temp_1 > 0) 
        {
            x_temp_2 = x_temp_1 + (y_temp_1 >> 2);
            y_temp_2 = y_temp_1 - (x_temp_1 >> 2);
            z_temp += cordic_z_table[2];
        }
        else 
        {
            x_temp_2 = x_temp_1 - (y_temp_1 >> 2);
            y_temp_2 = y_temp_1 + (x_temp_1 >> 2);
            z_temp -= cordic_z_table[2];
        }
```

## Result of Changes

Compared to baseline benchmark, the performance was:
- **0.000202 ms**

This change showed a drastic improvement in speed. While the assembly code is longer, it's also:
- A straight line, making it more branch predictable.
- Free of loop control overhead (`cmp`, `ble`)

This approach worked well due to the small, fixed loop size. For larger iteration counts or dynamic loops, partial unrolling techniques or other techniques may be more practical. However, other techniques will be explored to see what the best fit for our use case will be.

