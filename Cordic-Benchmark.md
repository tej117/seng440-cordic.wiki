The file cordic_benchmark.c is a file that is intended to execute a program a certain number of times while tracking the start and end time to get the exact time it takes for the program to complete. This all gets saved in a .csv file to store as performance metrics so that further renditions of the program getting run can be compared with different baselines.

The file additionally outputs the average execution time of the program over however many times it runs.

This is given a special rule in the Makefile such that when typing 'make benchmark', an executable is created of the cordic_benchmark.c file which when run, performs the benchmark performance testing explained above.