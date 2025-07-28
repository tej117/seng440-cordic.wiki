# Assembly Analysis

## Adding Registers
The temp variables from the baseline code have been replaced with:
```
register x_temp_1, y_temp_1, z_temp;
register x_temp_2, y_temp_2;
```

This resulted in few instructions and removed the `str` and `ldr` instructions.

## No Branching
The if-else block from the for loop got replaced with:
```
register sign = (y_temp_1 >> 31); // 0 or -1

x_temp_2 = x_temp_1 + (((y_temp_1 ^ sign) - sign) >> i);
y_temp_2 = y_temp_1 - (((x_temp_1 ^ sign) - sign) >> i);
z_temp   += ((cordic_z_table[i] ^ sign) - sign);

x_temp_1 = x_temp_2;
y_temp_1 = y_temp_2;
```

This resulted in the removal of the `ble` instruction, however, it added 4 (or so) operation that are dependant on each other (eor, sub, asr, add).

## Results of Combined Changes

Compared to the Baseline benchmark, the time was worse. It was:
- **0.000343 ms**

This is likely due to the addition of the new instructions when trying to remove the `ble` instruction. And since those new instructions were dependant on each other, it caused latency issues since the calls between each other had to wait.