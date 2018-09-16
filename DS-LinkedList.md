**API design of each data structure** 
***

???? What are the standard parameters to be passed on ?????

For all operations :   -> Head node/linkedlist container
                       -> Value/Node to be CRUD-ed
                     


BASE implementation: https://github.com/missionShri/SelfEvaluation/blob/master/src/com/selfevaluation/base/LinkedList.java
- Always pass in reference to head (node) for an operation. 

**Linked List**
***

- standardize use of current & prev : https://www.geeksforgeeks.org/linked-list-set-3-deleting-node
- **Only need prev when we were altering the list. Not for other safe operations**
- Much like https://www.geeksforgeeks.org/swap-nodes-in-a-linked-list-without-swapping-data/ , the problem statement is an operation/function within the DS. Classes such as LLOps are utility constructs which contain reference to linkedList as an attribute (which in-turn encapsulates the head node (which is the only pointer to any linkedlist)). So only (linkedlist==null) shouldn't suffice. Also makes sense to check for (linkedList.getHead) 

**Boundary conditions for each DS**
***

* null
* empty values
* single or double element array
* CRUD on the first or last element
* invalid input values
* negative values
* duplicates

* Is the array sorted , partially sorted
* space and time constraints etc. (O(1) space -> no extra space .... in-place editing)
* Adjustments to head pointer for single element list or when CRUD-ing first element
* Only need prev when we were altering the list. Not for other safe operations

* Recursive or iterative 

**Tricky ones**
***

Merge sorted list : https://www.geeksforgeeks.org/merge-two-sorted-linked-lists
Swap : https://www.geeksforgeeks.org/swap-nodes-in-a-linked-list-without-swapping-data/