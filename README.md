# Lab 1: Fundamentals of Algorithm Analysis & Complexity

## The Project
This laboratory experiment serves as the foundational study for the Analysis and Design of Algorithms course. The primary goal was to bridge the gap between theoretical Big-O notation and practical execution performance. By implementing various search and sequence algorithms, I analyzed how input size ($n$) impacts time complexity and system resources.

## Key Implementation Tasks
* **Growth Rate Visualization**: A comparative study of $O(n)$, $O(n^2)$, and $O(\log n)$ functions using Matplotlib to visualize how different complexities scale.
* **Search Complexity Analysis**: Implementation of Linear Search to practically measure and validate Best, Average, and Worst-case scenarios.
* **Recursion vs. Optimization**: A side-by-side performance comparison between Naive Recursion and Dynamic Programming (DP) using the Fibonacci sequence.
* **Recurrence Validation**: Using call counters to verify the mathematical recurrence relations of recursive functions.

## Technical Implementation
* **Language**: Python 3.13
* **Profiling**: I utilized high-precision timers (`time.perf_counter`) and the built-in `tracemalloc` library for memory tracking.
* **Data Handling**: `numpy` was used for generating test datasets and `matplotlib` for creating growth-rate plots.

## Insights
The experiment clearly demonstrated the "Exponential Wall"—showing how naive recursion (found in Task 3) becomes computationally infeasible for even moderately large values of $n$, whereas Dynamic Programming maintains linear efficiency.
