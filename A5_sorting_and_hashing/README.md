A5 – Sorting Algorithms
Aim

To implement different sorting algorithms using C++ and understand their working, comparisons, and time complexity.

Programs Included
A5.1 – Bubble Sort, Selection Sort and Insertion Sort

Implement three sorting algorithms and count the number of comparisons for the same input.

Bubble Sort: Compares adjacent elements and swaps them if necessary.
Selection Sort: Finds the smallest element and places it in the correct position.
Insertion Sort: Inserts each element into its correct position in the sorted portion.

File:

SortingComparison.cpp
A5.2 – Merge Sort and Quick Sort

Implement Merge Sort and Quick Sort using recursion.

Merge Sort: Divides the array into smaller parts and merges them in sorted order.
Quick Sort: Selects a pivot and partitions the array around it.
Demonstrates recursive calls and partition steps using a small array.

Files:

MergeSort.cpp
QuickSort.cpp
Requirements
C++ Compiler (GCC / G++)
Any C++ IDE or code editor
How to Compile and Run

Compile using:

bash
g++ filename.cpp -o output


Run on Windows:

bash
output.exe


Run on Linux:

bash
./output


Example:

bash
g++ SortingComparison.cpp -o SortingComparison
./SortingComparison

Time Complexity Comparison
Algorithm	Best Case	Average Case	Worst Case
Bubble Sort (optimized)	O(n)	O(n²)	O(n²)
Selection Sort	O(n²)	O(n²)	O(n²)
Insertion Sort	O(n)	O(n²)	O(n²)
Merge Sort	O(n log n)	O(n log n)	O(n log n)
Quick Sort	O(n log n)	O(n log n)	O(n²)
Concepts Used
Bubble Sort
Selection Sort
Insertion Sort
Merge Sort
Quick Sort
Recursion
Divide and Conquer
Comparison Counting
Array Manipulation
Conclusion

All sorting algorithms were successfully implemented in C++. Their working, comparison counts, recursive calls, and partition steps were studied using sample arrays.
