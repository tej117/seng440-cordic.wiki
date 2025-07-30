# Assembly Analysis

## Adding Registers

The temp variables from the baseline code have been replaced with:

```
register x_temp_1, y_temp_1, z_temp;
register x_temp_2, y_temp_2;
```

This resulted in few instructions and removed the str and ldr instructions.

## Results of Changes

Compared to baseline benchmark, the performance was relativly the same, with it being:
- **0.000250 ms**

Despite the use of registers, the performance remained largely unchanged. This is likely because:

- The ARM CPU cache is hitting effectively,
- The benchmark's workload is small enough that memory latency isn't a significant bottleneck.

In conclusion, even though no major performance gain was observed, this optimization will be retained going forward. It simplifies the assembly, avoids memory access overhead in principle, and may compound positively with other optimizations.