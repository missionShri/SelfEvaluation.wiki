**CRUD in a linked List**

* Insertion in an empty list
* Insertion in front of the list (no traversal required)
* Insertion at end of the list
* Insertion in between the nodes
* insert after a node
* insert before .a node
* insert at a position

Deleting : all above + {deleting a node}

**Linked List**
***

- standardize use of current & prev : https://www.geeksforgeeks.org/linked-list-set-3-deleting-node
- **Only need prev when we were altering the list. Not for other safe operations.
   Also needed for cases when doing CRUD (even addition/updates) before the node.**
- Much like https://www.geeksforgeeks.org/swap-nodes-in-a-linked-list-without-swapping-data/ , the problem statement is an operation/function within the DS. 
-Classes such as LLOps are utility constructs which contain reference to linkedList as an attribute (which in-turn encapsulates the head node (which is the only pointer to any linkedlist)). So only (linkedlist==null) shouldn't suffice. Also makes sense to check for (linkedList.getHead) 

- **Pattern for CRUD:**
***
* input validation
* zero-element (null or empty)
* current = 1st  element (head) & prev = prevToCurrent
* while ( current != last->next && **_other custom condition_** )
* After the while loop, First if-condition-check (current == null)
* Second-if-condition-check : **_other custom condition_**
* DS pointer manipulation
  * first perform manipulation on the free-node, to let it take shape of the list pointer
  * then transform next/prev of the current list node to start associating to the new node
  * finally manipulate the list node 

**Stack**
***

No traversal required

**Tricky ones**
***

* Merge sorted list : https://www.geeksforgeeks.org/merge-two-sorted-linked-lists
* Swap : https://www.geeksforgeeks.org/swap-nodes-in-a-linked-list-without-swapping-data/
* The Great Tree-List Recursion Problem :  https://www.geeksforgeeks.org/the-great-tree-list-recursion-problem/
* QuickSort on Doubly Linked List : https://www.geeksforgeeks.org/quicksort-for-linked-list/
* Merge Sort for Doubly Linked List : https://www.geeksforgeeks.org/merge-sort-for-doubly-linked-list/