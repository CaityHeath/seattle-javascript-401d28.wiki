Linked lists are a data structure made up on nodes which point each other. There are two kinds, singly and doubly linked lists. A singly linked list has only one reference which points to the next node in the list. A doubly linked list has 2 references one points to next and the other to previous. 

## Traversal 
Linked lists shouldn't be traversed with a for loop. Instead they rely on the next value in each node. Best approach for traversal is to use a while loop. At each iterations next is checked against null. 


## Big O 
the space efficiency of traversing a linked list would be O(1). The reason for this is that we replace the current head node each time so there is no new space being allocated during the traversal. 