## Tree Traversals
Unlike linear data structures (Array, Linked List, Queues, Stacks, etc) which have only one logical way to traverse them, trees can be traversed in different ways. Following are the generally used ways for traversing trees.

Depth First Traversals:
> 1. Inorder
> 2. Preorder
> 3. Postorder

#### Inorder Traversal:

Algorithm Inorder(tree)
> 1. Traverse the left subtree, i.e., call Inorder(left-subtree)
> 2. Visit the root.
> 3. Traverse the right subtree, i.e., call Inorder(right-subtree)

Uses of Inorder

In case of binary search trees (BST), Inorder traversal gives nodes in non-decreasing order. To get nodes of BST in non-increasing order, a variation of Inorder traversal where Inorder traversal is reversed, can be used.

#### Preorder Traversal:

Algorithm Preorder(tree)
> 1. Visit the root.
> 2. Traverse the left subtree, i.e., call Preorder(left-subtree)
> 3. Traverse the right subtree, i.e., call Preorder(right-subtree) 

Uses of Preorder
Preorder traversal is used to create a copy of the tree. Preorder traversal is also used to get prefix expression on of an expression tree.

1. [Tree Traversals](http://www.geeksforgeeks.org/618/)