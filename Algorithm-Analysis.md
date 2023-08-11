# Algorithm Analysis

## Objectives
> - To understand why algorithm analysis is important.
> - To be able to use Big O to describe execution time.
> - To understand the Big O execution time of common operations on Python lists and dictionaries.
> - To understand how the implementation of Python data impacts algorithm analysis.
> - To understand how to benchmark simple Python programs.

## What Is Algorithm Analysis?
> Algorithm analysis is concerned with comparing algorithms based upon the amount of computing resources that each algorithm uses. We want to be able to consider two algorithms and say that one is better than the other because it is more efficient in its use of those resources or perhaps because it simply uses fewer.

> At this point, it is important to think more about what we really mean by computing resources. There are two different ways to look at this. One way is to consider the amount of space or memory an algorithm requires to solve the problem... As an alternative to space requirements, we can analyze and compare algorithms based on the amount of time they require to execute. This measure is sometimes referred to as the execution time or running time of the algorithm.

> One way we can measure the execution time for the function `sum_of_n` is to do a benchmark analysis. This means that we will track the actual time required for the program to compute its result. In Python, we can benchmark a function by noting the starting time and ending time within the system we are using. In the `time` module there is a function called `time` that will return the current system clock time in seconds since some arbitrary starting point.

> The example below shows the function `sum_of_n` with the timing calls embedded before and after the summation. The function returns a tuple consisting of the result and the amount of time (in seconds) required for the calculation. If we perform five invocations of the function, each computing the sum of the first 10,000 integers, we get the following:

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
> Now consider the example below, which shows a different means of solving the summation problem. This function, `sum_of_n_1`, takes advantage of a closed equation to compute the sum of the first n integers without iterating.

```python
import time

def sum_of_n_2(n):
    start = time.time()

    the_sum = (n * (n + 1)) / 2

    end = time.time()

    return the_sum, end - start

print("Sum is %d required %10.7f seconds" % sum_of_n_2(10000))
print("Sum is %d required %10.7f seconds" % sum_of_n_2(100000))
print("Sum is %d required %10.7f seconds" % sum_of_n_2(1000000))
print("Sum is %d required %10.7f seconds" % sum_of_n_2(10000000))
print("Sum is %d required %10.7f seconds" % sum_of_n_2(100000000))

"""Output
Sum is 50005000 required 0.00000095 seconds
Sum is 5000050000 required 0.00000191 seconds
Sum is 500000500000 required 0.00000095 seconds
Sum is 50000005000000 required 0.00000095 seconds
Sum is 5000000050000000 required 0.00000119 seconds
"""
```
> There are two important things to notice about this output. First, the times recorded above are shorter than any of the previous examples. Second, they are very consistent no matter what the value of `n`. It appears that `sum_of_n_2` is hardly impacted by the number of integers being added.

> But what does this benchmark really tell us? Intuitively, we can see that the iterative solutions seem to be doing more work since some program steps are being repeated. This is likely the reason it is taking longer. 

## Big O Notation
> A good basic unit of computation for comparing the summation algorithms shown earlier might be the number of assignment statements performed to compute the sum.

> In the function `sum_of_n`, the number of assignment statements is 1 (`the_sum = 0`) plus the value of *n* (the number of times we perform `the_sum = the_sum + i`). We can denote this by a function, call it `T`, where `T(n) = 1 + n`. The parameter *n* is often referred to as the “size of the problem,” and we can read this as “`T(n)` is the time it takes to solve a problem of size `n`, namely `1 + n` steps.”

> Computer scientists prefer to take this analysis technique one step further. It turns out that the exact number of operations is not as important as determining the most dominant part of the `T(n)` function. In other words, as the problem gets larger, some portion of the `T(n)` function tends to overpower the rest. This dominant term is what, in the end, is used for comparison. The **order of magnitude** function describes the part of `T(n)` that increases the fastest as the value of n increases. Order of magnitude is often called **Big O notation** (for *order*) and written as `O(f(n))`. It provides a useful approximation of the actual number of steps in the computation.

> In the above example, `T(n) = 1 + n`. As *n* gets larger, the constant 1 will become less and less significant to the final result. If we are looking for an approximation for `T(n)`, then we can drop the 1 and simply say that the running time is `O(n)`. It is important to note that the 1 is certainly significant for `T(n)`. However, as *n* gets large, our approximation will be just as accurate without it.

### Common Functions for Big O
> Although we do not see this in the summation example, sometimes the performance of an algorithm depends on the exact values of the data rather than simply the size of the problem. For these kinds of algorithms we need to characterize their performance in terms of **best-case**, **worst-case**, or **average-case** performance. The worst-case performance refers to a particular data set where the algorithm performs especially poorly, whereas a different data set for the exact same algorithm might have extraordinarily good (best-case) performance. However, in most cases the algorithm performs somewhere in between these two extremes (average-case performance).

| **f(n)** | **Name** |
| --- | --- |
| 1 | **Constant** |
| log *n* | **Logarithmic** |
| *n* | **Linear** |
| *n* log *n* | **Log linear** |
| *n*^2 | **Quadratic** |
| *n*^3 | **Cubic** |
| 2^n | **Exponential** |

> The figure below shows graphs of the common functions from the table above. Notice that when *n* is small, the functions are not very well defined with respect to one another. It is hard to tell which is dominant. However, as *n* grows, there is a definite relationship and it is easy to see how they compare with one another.

![PlotComonBifOFunctions](https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/70bbaa22-f2c7-4afe-bade-4ed0746ba5d2)

## Source
[Objectives](https://runestone.academy/ns/books/published/pythonds3/AlgorithmAnalysis/Objectives.html)

[Algoithm Analysis](https://runestone.academy/ns/books/published/pythonds3/AlgorithmAnalysis/WhatIsAlgorithmAnalysis.html)

[Big O Notation](https://runestone.academy/ns/books/published/pythonds3/AlgorithmAnalysis/BigONotation.html)
