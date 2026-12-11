# Assignment 2: Student Performance & Ranking Management System

## 1. Name

**Name:** YOUR NAME HERE
**Assignment No.:** 2
**Title:** Student Performance & Ranking Management System

## 2. Problem Statement

A college wants to maintain student academic records in a digital system. The system should allow users to add, update, delete, and display student records containing details such as Roll Number, Name, Program, and Marks. Faculty members should be able to search for a student using Roll Number and arrange student records based on Roll Number, Name, or Total Marks to generate merit lists. The system should use arrays to store student records and implement appropriate searching and sorting algorithms to efficiently manage and analyze student performance.

## 3. Theory

### Arrays
An array stores elements in contiguous memory, so any element is reachable in O(1) by index. Insertion at the end is O(1); deletion needs shifting of the following elements, which is O(n).

### Searching
* **Linear search** - check every element one by one. O(n); works on unsorted data.
* **Binary search** - repeatedly halve the search range of a **sorted** array. O(log n).

### Sorting algorithms used
| Algorithm | Sorted by | Best | Worst | Stable |
|---|---|---|---|---|
| Bubble sort | Roll Number | O(n) | O(n^2) | Yes |
| Selection sort | Name | O(n^2) | O(n^2) | No |
| Insertion sort | Marks (descending) | O(n) | O(n^2) | Yes |

A **merit list** is simply the student array sorted by marks in descending order, with ranks 1, 2, 3, ... assigned in that order.

