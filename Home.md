# PRIORITY TASK SCHEDULING

Using Fibonacci Heaps and Linked List

## Table of Contents

**[Table of Contents](#_bfjtlnm5fe89) 3**

**[1. Introduction](#_cvbquec6sbep) 4**

[1.1. Data Structure Created](#_75lsouxlzfbf) 4

**[3. Fibonacci Heap](#_pkbdoykjv8m3) 5**

[3.1. What if Fibonacci Heap](#_9hd7qc5kxabe) 6

[3.2. Functions](#_bfipsjgykmsl) 6

[3.2.1. Insertion](#_488fn1lekafc) 6

[3.3.2. Extract Min](#_wc5euaumtigg) 6

[3.3. Advantages](#_9a8e7ok9mf6s) 7

**[4. Linked List](#_p11hgn0qpm0) 7**

[4.1. What is Linked List](#_r5rfmqd9p9oi) 7

[4.2. Functions](#_ur1oiwjcvze0) 8

[4.2.1. Append](#_4d7j5pnhrxa) 8

[4.2.2. Deleting a Node](#_5lwvd9djjyxm) 8

[4.3. Advantages](#_vlw4rjz344vl) 8

**[5. Algorithm](#_ydp5tc6s77df) 8**

[5.1. Insert Task](#_sbh2xr7upgqs) 9

[5.2. Get Top Priority Task](#_ypjl0mjy10cq) 9

[5.3. Display All Tasks](#_ms72jakoy6sk) 9

**[5. Results](#_ocv0oumgtlul) 23**

[5.1. Analysis](#_zda6rw38go2w) 23



## 1. Introduction

The priority task scheduling is a process in which tasks can be stored and retrieved according to the priority assigned to them. This can be used in wide range of applications from Operating Systems, Load Balancing to Team Management in Organisations.

To implement the Priority Task Scheduling, a custom data structure is created using a linked list and fibonacci heap.

All tasks are stored in this data structure according to the priority assigned to it.

## 1.1. Data Structure Created

This is basically a fibonacci heap with each node is a struct containing the following:

1. The basic fibonacci heap elements - left sibling, right sibling, etc.,
2. Priority of the Node - An int value
3. Linked List Struct.

Linked List Struct Contains the following:

1. The basic Linked List elements - head, rear, etc.,
2. Task Struct

Task Struct Contains the following:

1. Task Name
2. Task Description
3. Task date
4. Task assigned to
5. Task Priority Rank

This data structure has following operations:

1. Insert Task
2. Get Top Priority Task
3. Display All Tasks

Each task will be displayed in a specific format and while reading the task, it reads all the task details present in the Task Node.

The diagram below illustrates the data structure construction. Each node of the Fibonacci Heap is associated with a priority rank. All the tasks with that priority rank goes as an element to the linked list inside each Fibonacci heap node. And the linked list follows FIFO strategy and acts like a queue. So when a task is retrieved, the first task of the least priority rank will be displayed and removed from the heap.

![](RackMultipart20220124-4-xveisr_html_23c7a9c6f0faae39.png)

## 3. Fibonacci Heap

In computer science, a Fibonacci heap is a data structure for priority queue operations, consisting of a collection of heap-ordered trees. It has a better amortized running time than many other priority queue data structures including the binary heap and binomial heap. Michael L. Fredman and Robert E. Tarjan developed Fibonacci heaps in 1984 and published them in a scientific journal in 1987. Fibonacci heaps are named after the Fibonacci numbers, which are used in their running time analysis.

## 3.1. What if Fibonacci Heap

A Fibonacci heap is a collection of trees satisfying the minimum-heap property, that is, the key of a child is always greater than or equal to the key of the parent. This implies that the minimum key is always at the root of one of the trees. Compared with binomial heaps, the structure of a Fibonacci heap is more flexible. The trees do not have a prescribed shape and in the extreme case the heap can have every element in a separate tree. This flexibility allows some operations to be executed in a lazy manner, postponing the work for later operations.

In a fibonacci heap, a node can have more than two children or no children at all. Also, it has more efficient heap operations than that supported by the binomial and binary heaps. The fibonacci heap is called a fibonacci heap because the trees are constructed in a way such that a tree of order n has at least Fn+2 nodes in it, where Fn+2 is the (n + 2)th Fibonacci number.

**Properties of a Fibonacci Heap**

- It is a set of min heap-ordered trees. (i.e. The parent is always smaller than the children.)
- A pointer is maintained at the minimum element node.
- It consists of a set of marked nodes. (Decrease key operation)
- The trees within a Fibonacci heap are unordered but rooted.

## 3.2. Functions

Following are the functions of Fibonacci Heap we use in this Project:

### 3.2.1. Insertion

Inserting a node into an already existing heap follows the steps below.

1. Create a new node for the element.
2. Check if the heap is empty.
3. If the heap is empty, set the new node as a root node and mark it min.
4. Else, insert the node into the root list and update min.

### 3.3.2. Extract Min

It is the most important operation on a fibonacci heap. In this operation, the node with minimum value is removed from the heap and the tree is re-adjusted.

The following steps are followed:

1. Delete the min node.
2. Set the min-pointer to the next root in the root list.
3. Create an array of size equal to the maximum degree of the trees in the heap before deletion.
4. Do the following (steps 5-7) until there are no multiple roots with the same degree.
5. Map the degree of current root (min-pointer) to the degree in the array.
6. Map the degree of the next root to the degree in array.
7. If there are more than two mappings for the same degree, then apply union operation to those roots such that the min-heap property is maintained (i.e. the minimum is at the root).

## 3.3. Advantages

A Fibonacci heap is much better than a binary or binomial heap when b is smaller than a by a non-constant factor. It is also possible to merge two Fibonacci heaps in constant amortized time, improving on the logarithmic merge time of a binomial heap, and improving on binary heaps which cannot handle merges efficiently.

**Complexities:**

1. Insertion: O(1)
2. Extract Min: O(logn)

## 4. Linked List

In computer science, a linked list is a linear collection of data elements whose order is not given by their physical placement in memory. Instead, each element points to the next. It is a data structure consisting of a collection of nodes which together represent a sequence. In its most basic form, each node contains: data, and a reference (in other words, a link) to the next node in the sequence. This structure allows for efficient insertion or removal of elements from any position in the sequence during iteration. More complex variants add additional links, allowing more efficient insertion or removal of nodes at arbitrary positions. A drawback of linked lists is that access time is linear (and difficult to pipeline). Faster access, such as random access, is not feasible. Arrays have better cache locality compared to linked lists.

## 4.1. What is Linked List

Linked lists are among the simplest and most common data structures. They can be used to implement several other common abstract data types, including lists, stacks, queues, associative arrays, and S-expressions, though it is not uncommon to implement those data structures directly without using a linked list as the basis.

## 4.2. Functions

The following are the function of linked list used in this project:

### 4.2.1. Append

The new node is always added after the last node of the given Linked List. For example if the given Linked List is 5-\&gt;10-\&gt;15-\&gt;20-\&gt;25 and we add an item 30 at the end, then the Linked List becomes 5-\&gt;10-\&gt;15-\&gt;20-\&gt;25-\&gt;30.

Since a Linked List is typically represented by the head of it, we have to traverse the list till the end and then change the next to last node to a new node.

### 4.2.2. Deleting a Node

To delete a node from the linked list, we need to do the following steps.

1. Find the previous node of the node to be deleted.
2. Change the next of the previous node.
3. Free memory for the node to be deleted.

## 4.3. Advantages

- Dynamic data structure: A linked list is a dynamic arrangement so it can grow and shrink at runtime by allocating and deallocating memory. So there is no need to give the initial size of the linked list.
- No memory wastage: In the Linked list, efficient memory utilization can be achieved since the size of the linked list increase or decrease at run time so there is no memory wastage and there is no need to pre-allocate the memory.
- Implementation: Linear data structures like stack and queues are often easily implemented using a linked list.
- Insertion and Deletion Operations: Insertion and deletion operations are quite easier in the linked list. There is no need to shift elements after the insertion or deletion of an element; only the address present in the next pointer needs to be updated.

## 5. Algorithm

This data structure has following operations:

1. Insert Task
2. Get Top Priority Task
3. Display All Tasks

## 5.1. Insert Task

Algorithm used to insert a task:

1. Find the priority of the task.
2. Find priority rank = 100-priority
3. Check if the Fibonacci Heap is created and not empty.
4. If empty, add the new task in the min node and set the min node priority rank.
5. Find if a node already exists with that priority in the Fibonacci Heap.
6. If it exists, append the task to the linked list in that node.
7. If it doesn&#39;t exist, insert a new node in Fibonacci Heap and set it&#39;s priority rank to the priority rank of the given task.

## 5.2. Get Top Priority Task

Algorithm used to extract the top priority task:

1. Extract min from the fibonacci heap.
2. Do Not delete the node, just extract it.
3. Once, min is extracted, run delete on the last element of the linked list.
4. Display that task alone.
5. If the linked list is empty, delete the linked list and the node in the fibonacci heap.

## 5.3. Display All Tasks

Algorithm used to display all tasks:

1. Traverse across the entire heap and pick each node one after the other.
2. Run display linked list function on the linked list.
3. It, in turn, executes display tasks iteratively for all elements in the linked list.
4. Each task is displayed in the specific format as mentioned.


## 6. Results

## 6.1. Analysis

This data structure has following operations and their time complexities are:

1. Insert Task : O(1) x O(1) = O(1)
2. Get Top Priority Task : O(1) x O(logn) = O(logn)
3. Display All Tasks : O(n^2)

**Amortized analysis:**

1. Insert Task : O(1)
2. Get Top Priority Task : O(1)
3. Display All Tasks : O(n^2)