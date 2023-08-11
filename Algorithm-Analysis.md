# Algorithm Analysis

## Objectives
- To understand why algorithm analysis is important.
- To be able to use Big O to describe execution time.
- To understand the Big O execution time of common operations on Python lists and dictionaries.
- To understand how the implementation of Python data impacts algorithm analysis.
- To understand how to benchmark simple Python programs.

## What Is Algorithm Analysis?
To answer the question, we must distinguish between an algorithm, a general step-by-step instruction set for problem-solving, and a program, the specific encoding of an algorithm in a programming language.

> Algorithm analysis is concerned with comparing algorithms based upon the amount of computing resources that each algorithm uses. We want to be able to consider two algorithms and say that one is better than the other because it is more efficient in its use of those resources or perhaps because it simply uses fewer.

> At this point, it is important to think more about what we really mean by computing resources. There are two different ways to look at this. One way is to consider the amount of space or memory an algorithm requires to solve the problem... As an alternative to space requirements, we can analyze and compare algorithms based on the amount of time they require to execute. This measure is sometimes referred to as the execution time or running time of the algorithm.

> One way we can measure the execution time for the function `sum_of_n` is to do a benchmark analysis. This means that we will track the actual time required for the program to compute its result. In Python, we can benchmark a function by noting the starting time and ending time within the system we are using. In the `time` module there is a function called `time` that will return the current system clock time in seconds since some arbitrary starting point.

The example below shows the function `sum_of_n` with the timing calls embedded before and after the summation. The function returns a tuple consisting of the result and the amount of time (in seconds) required for the calculation. If we perform five invocations of the function, each computing the sum of the first 10,000 integers, we get the following:

```python
import time

def sum_of_n_1(n):
    start = time.time()

    the_sum = 0
    for i in range(1, n + 1):
        the_sum = the_sum + i

    end = time.time()

    return the_sum, end - start

for i in range(5):
    print("Sum is %d required %10.7f seconds" % sum_of_n_2(10000))

for i in range(5):
    print("Sum is %d required %10.7f seconds" % sum_of_n_2(100000))

for i in range(5):
    print("Sum is %d required %10.7f seconds" % sum_of_n_2(1000000))

"""Output

Sum is 50005000 required  0.0018950 seconds
Sum is 50005000 required  0.0018620 seconds
Sum is 50005000 required  0.0019171 seconds
Sum is 50005000 required  0.0019162 seconds
Sum is 50005000 required  0.0019360 seconds

Sum is 5000050000 required  0.0199420 seconds
Sum is 5000050000 required  0.0180972 seconds
Sum is 5000050000 required  0.0194821 seconds
Sum is 5000050000 required  0.0178988 seconds
Sum is 5000050000 required  0.0188949 seconds

Sum is 500000500000 required  0.1948988 seconds
Sum is 500000500000 required  0.1850290 seconds
Sum is 500000500000 required  0.1809771 seconds
Sum is 500000500000 required  0.1729250 seconds
Sum is 500000500000 required  0.1646299 seconds
"""
```
Now consider the example below, which shows a different means of solving the summation problem. This function, `sum_of_n_2`, takes advantage of a closed equation to compute the sum of the first n integers without iterating.

```python
import time

def sum_of_n_3(n):
    start = time.time()

    the_sum = (n * (n + 1)) / 2

    end = time.time()

    return the_sum, end - start

print("Sum is %d required %10.7f seconds" % sum_of_n_2(100000))

print("Sum is %d required %10.7f seconds" % sum_of_n_2(100000))

print("Sum is %d required %10.7f seconds" % sum_of_n_2(100000))
```