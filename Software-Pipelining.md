# Assembly Analysis

## Software Pipelining of For Loop

```
    /** Prologue for loop **/
    y_shift = y_temp_1 >> 0;
    x_shift = x_temp_1 >> 0;
    z_angle = cordic_z_table[0];

    for (i = 0; i < CORDIC_NUM_ITERATIONS - 1; ++i)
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

        // Loading Values for Next Iteration in Parallel
        y_shift = y_temp_1 >> (i + 1);
        x_shift = x_temp_1 >> (i + 1);
        z_angle = cordic_z_table[i + 1];
    }

    /** Epilogue for loop **/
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
```

## Results of Changes

Compared to the baseline benchmark, the performance was:

- **0.000260 ms**

The performance was slightly worse, with no clear improvement over the baseline. The assumption is that the iterations are short and dependent on the previous iteration, meaning that there is little independent computation to schedule ahead and little room for parallelism. So the entire purpose of software pipelining is hardly applicable in the case of CORDIC. 

Additionally, as with all benchmarking, results are subject to runtime noise (e.g., OS activity, cache effects). Since the observed performance remains close to the baseline, the change likely introduced no meaningful gain or loss. If pipelining had a strong positive impact, the variation would trend below the baseline more consistently. Instead, this result suggests that manual pipelining is unnecessary