# Recursion

## Objectives
To understand that complex problems that may otherwise be difficult to solve may have a simple recursive solution.
To learn how to formulate programs recursively.
To understand and apply the three laws of recursion.
To understand recursion as a form of iteration.

## What Is Recursion?
**Recursion** is a method of solving problems that involves breaking a problem down into smaller and smaller subproblems until you get to a small enough problem that it can be solved trivially. Usually recursion involves a function calling itself. While it may not seem like much on the surface, recursion allows us to write elegant solutions to problems that may otherwise be very difficult to program.

## The Three Laws of Recursion
Like robots in Asimov’s stories, all recursive algorithms must obey three important laws:
1. A recursive algorithm must have a base case.
2. A recursive algorithm must change its state and move toward the base case.
3. A recursive algorithm must call itself recursively.

A base case is typically a problem that is small enough to solve directly.

To obey the second law, we must arrange for a change of state that moves the algorithm toward the base case. A change of state means that some data that the algorithm is using is modified. Usually the data that represents our problem gets smaller in some way.

The final law is that the algorithm must call itself. When we talk about recursion it may seem that we are talking ourselves in circles. We have a problem to solve with a function, but that function solves the problem by calling itself! But the logic is not circular at all; the logic of recursion is an elegant expression of solving a problem by breaking it down into a smaller and easier problems.

## Source
[Objectives](https://runestone.academy/ns/books/published/pythonds3/Recursion/Objectives.html)

[What Is Recursion](https://runestone.academy/ns/books/published/pythonds3/Recursion/WhatIsRecursion.html)

[Three Laws of Recursion](https://runestone.academy/ns/books/published/pythonds3/Recursion/TheThreeLawsofRecursion.html)




