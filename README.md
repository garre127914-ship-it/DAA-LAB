PRATICAL 01

SUMMARY: algorithms: Bubble Sort, Selection Sort, Insertion Sort, Merge Sort, and Quick Sort. The program generates an array of 100 random integers, sorts the array using each algorithm, and measures the execution time in microseconds using Python's time.perform_counter() function. The recorded execution times show that Quick Sort is the fastest, followed by Merge Sort and Insertion Sort, while Bubble Sort is the slowest.

CONCLUSION: This practical demonstrates the differences in efficiency among various sorting algorithms. The results indicate that Quick Sort provides the best performance for the given dataset, while Merge Sort also performs efficiently. Bubble Sort and Selection Sort take more time because of their higher time complexity. Therefore, advanced sorting algorithms such as Quick Sort and Merge Sort are more suitable for handling large datasets, whereas simpler algorithms like Bubble Sort and Selection Sort are mainly useful for learning and small datasets.

PRATICAL 02

SUMMARY: This practical implements and compares the performance of Linear Search and Binary Search algorithms. A sorted array of 100,000 elements is created, and both algorithms are used to search for a user-specified element.

CONCLUSION : The experiment demonstrates that Binary Search is much more efficient than Linear Search for searching in a sorted array. Linear Search has a time complexity of O(n), whereas Binary Search has a time complexity of O(log n). The measured execution times confirm that Binary Search requires considerably less time to locate an element, especially as the dataset size increases. Therefore, Binary Search is the preferred algorithm for searching in large sorted datasets, while Linear Search is suitable for small or unsorted collections.

PRATICAL 03

SUMMARY: The practical implements Heap Sort using a Max Heap. The program first creates an array of random integers based on the user-specified size. It then builds a Max Heap using the max_heapify() function and repeatedly moves the largest element to the end of the array. Finally, the array is displayed in ascending order.

CONCLUSION: The experiment demonstrates that Heap Sort is an efficient comparison-based sorting algorithm. It uses a Max Heap to repeatedly select the largest element and place it in its correct position. Heap Sort has a time complexity of O(n log n) in the best, average, and worst cases, making it suitable for sorting large datasets.

PRATICAL 04

Summary: The program calculates the factorial of a non-negative integer using an iterative loop and measures its execution time. It has O(n) time complexity and O(1) space complexity.

Conclusion: The program efficiently calculates factorial using iteration with O(n) time and O(1) space. It also measures the execution time of the calculation.

PRACTICAL 05

Summary
This program solves the 0/1 Knapsack Problem using Dynamic Programming.
It finds the maximum value by deciding whether to include or exclude each item.

Conclusion
The program efficiently determines the optimal selection of items without exceeding the given knapsack capacity

PRACTICAL 6
Summary

The program uses Dynamic Programming to find the optimal order of multiplying a chain of matrices with the minimum scalar multiplications.

Conclusion

Matrix Chain Order efficiently finds the minimum multiplication cost using a DP table with O(n³) time and O(n²) space.

PRACTICAL 07

SUMMARY: The Making Change Problem uses Dynamic Programming to find the minimum number of coins for a given amount. The Iterative Factorial program calculates factorial using a loop. Both programs are simple and efficient.

Conclusion

These programs improve understanding of basic algorithms and programming logic. They provide efficient solutions with less complexity.

practical 08
Summary

This program implements DFS and BFS graph traversal algorithms using Python.
DFS uses a stack to explore nodes deeply, while BFS uses a queue to visit nodes level by level.
The program takes a starting node from the user and displays both traversal orders.

Conclusion

The program successfully demonstrates the working of DFS and BFS algorithms.
DFS is useful for exploring paths deeply, whereas BFS is useful for level-by-level traversal.
Both algorithms are important techniques for searching and traversing graphs efficiently.

PRACTICAL 09
Summary:
The program implements Prim's Algorithm to find the Minimum Spanning Tree (MST) of a weighted graph. It uses an adjacency matrix to represent the graph and starts from the first vertex. At each step, it selects the minimum-weight edge that connects a selected vertex to an unselected vertex. The program continues until all vertices are connected.

Conclusion:
The program successfully finds the Minimum Spanning Tree using a greedy approach. It connects all vertices with minimum edge weights and displays the selected edges and their weights.

PRACTICAL 10

Summary:
This program implements Kruskal’s Algorithm to find the Minimum Spanning Tree (MST) of a weighted graph. It sorts all edges according to their weights and uses the find() function to check the parent of each vertex. The algorithm selects the smallest edge that does not form a cycle and calculates the total cost of the selected edges.

Conclusion:
The program successfully finds the Minimum Spanning Tree using Kruskal’s greedy approach. It connects all vertices with the minimum possible total edge cost while avoiding cycles. For the given graph, the MST has a total cost of 6.

PRACTICAL 11

Summary:
This program implements the Floyd–Warshall algorithm to find the shortest distances between all pairs of vertices in a graph. It updates the distance matrix by checking whether a shorter path exists through an intermediate vertex.

Conclusion:
The program successfully calculates the shortest paths between all pairs of vertices using the Floyd–Warshall algorithm. It efficiently updates the distance matrix and displays -1 for vertices that are unreachable.

PRACTICAL 12
Summary:
This program implements the Travelling Salesman Problem (TSP) using Dynamic Programming with Bitmasking to find the minimum cost of visiting all cities exactly once. It uses a DP table to store minimum costs and determines the optimal tour by returning to the starting city.

Conclusion:
The program successfully finds the minimum tour cost using Dynamic Programming. This method reduces repeated calculations and efficiently solves the TSP for a small number of cities.
