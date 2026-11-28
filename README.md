# Lab11_Multiprocessing / Lab12_Multithreading

## Overview

`mandelmovie` uses `getopt` to read the number of child processes (`-n`), then runs the provided `mandel` program 50 times with `fork()` and `execl()`, shrinking the scale each frame to zoom into the Mandelbrot set. The parent never lets more than `n` children run at once, waits for all of them to finish, and the 50 frames are combined into a movie with `ffmpeg`

Multiprocessing:
`mandel` now takes a -t <threads> option (1 to 20, default 1) that sets how many pthreads are used to compute a single image. compute_image() splits the image into t horizontal bands of rows.

Usage:
time ./mandelmovie -n N -t T

## Results

![image alt](https://github.com/LoganAmar/Lab11_Multiprocessing/blob/261033f4ad44dbb4dfb67e761eaf02c603a8a891/mandel_runtime.png)

![image_alt](https://github.com/LoganAmar/Lab11_Multiprocessing/blob/2d614af9139e93bc65fead0c372f9eb94855b3a3/Processes%26Threads.png)

As number of children processes increase, the runtime decreases at a decreasing rate.

Multiprocessing seems to have impacted runtime more. In the table for example, 1 process and 5 threads took longer than 5 processes and 1 thread, and this is the case for all runtimes like this.

The optimal runtime was found to be 20 processes and 20 threads
