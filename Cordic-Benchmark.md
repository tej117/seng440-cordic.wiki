# Purpose

The file **cordic_benchmark.c** is a file that is intended to execute a program a certain number of times while tracking the start and end time of execution to get the exact time it takes for the program to complete. This all gets saved in a **.csv** file to store as a performance metrics so that further renditions of the program getting run can be compared with different baselines.

- It outputs a .csv file with time of execution for each time its run (currently runs 1000 times).
- It outputs the average execution time of the program by taking the average of all times it runs.

# How It Works

At the top of the file, it contains `#define _POSIX_C_SOURCE 199309L`. This enables access to `clock_gettime()` and `CLOCK_MONOTONIC` on Linux systems like the Raspberry Pi (which we are using).

## Timer Function

```
double get_time_ms() {
    struct timespec t;
    clock_gettime(CLOCK_MONOTONIC, &t);
    return t.tv_sec * 1000.0 + t.tv_nsec / 1e6;
}
```

This measures the precise time in milliseconds. `clock_gettime(CLOCK_MONOTONIC, &t)` gives time unaffected by system time changes. And lastly, it returns time in milliseconds by converting seconds and nanoseconds into milliseconds.

## Main Function (Core Functionality Addressed)

```
#define FIXED_POINT_SCALE (1 << 15)
#define NUM_RUNS 1000
```
This defines the fixed-point format and the number of times the benchmark should run.

```
    double total_time = 0.0;

    for (int i = 0; i < NUM_RUNS; i++) {
        int32_t x = 27852;  // ≈ 0.85 in Q1.15
        int32_t y = 24903;  // ≈ 0.76 in Q1.15
        int32_t z = 0;

        double start = get_time_ms();
        cordic_v_fixed_point(&x, &y, &z);
        double end = get_time_ms();

        double elapsed = end - start;
        total_time += elapsed;

        fprintf(fp, "%d,%.6f\n", i + 1, elapsed);
    }
``` 

This loop essentially simulates a 2D input vector using the Q1.15 fixed-point format and sets the z coordinate to 0 because that is what's required for vectoring mode.

The `get_time_ms()` gets called once prior to running the program for start time, and once after the program is done for end time. 

And at the end of the loop, it calculates the time it took for the program to run and adds it to `total_time`, a variable that tracks the total time going through all iterations. And it also adds the execution time of the program to the **.csv** file.

```
    printf("Benchmark complete.\n");
    printf("Output written to: cordic_benchmark_results.csv\n");
    printf("Average time: %.6f ms over %d runs\n", total_time / NUM_RUNS, NUM_RUNS);
```

And lastly, the main function ends with a few print statements, however the main print statements is that it outputs the average execution time out out all the runs.

# Makefile

In the Makefile, a new rule is created:
```
benchmark: cordic_benchmark.c src/cordic_v_fixed_point.c
	$(CC) $(CFLAGS) -o cordic_benchmark cordic_benchmark.c src/cordic_v_fixed_point.c -lm
```

This special rule is run when typing `make benchmark`, which creates an executable for **cordic_benchmark.c** which is called **cordic_benchmark**. And then when **cordic_benchmark** is run, it performs the benchmark performance testing explained above.