Linked lists are a linear data structure made up on nodes which point each other. There are three kinds, singly and doubly linked lists and circular linked lists. A singly linked list has only one reference which points to the next node in the list. A doubly linked list has 2 references one points to next and the other to previous. Nodes only contain the data that they are carrying and their reference. 


![](https://cdn-images-1.medium.com/max/1600/1*AeMDLFUjR0w0J4n8CP4H6g.jpeg)

A similar data structure would be an array however, arrays take up a lot more memory than a linked list. Nodes can be scattered in different locations in memory. An array takes up a block of memory. Dynamic data structures can shrink and grow

## Traversal 
Linked lists shouldn't be traversed with a for loop. Instead they rely on the next value in each node. Best approach for traversal is to use a while loop. At each iterations next is checked against null. 


## Big O 
the space efficiency of traversing a linked list would be O(1). The reason for this is that we replace the current head node each time so there is no new space being allocated during the traversal. 