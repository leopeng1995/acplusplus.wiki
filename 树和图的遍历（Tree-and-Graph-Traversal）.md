## 树的遍历 Tree Traversals

Unlike linear data structures (Array, Linked List, Queues, Stacks, etc) which have only one logical way to traverse them, trees can be traversed in different ways. Following are the generally used ways for traversing trees.

> Depth First Traversals:
> > 1. Inorder
> > 2. Preorder
> > 3. Postorder

#### Inorder Traversal:

> Algorithm Inorder(tree)
> > 1. Traverse the left subtree, i.e., call Inorder(left-subtree)
> > 2. Visit the root.
> > 3. Traverse the right subtree, i.e., call Inorder(right-subtree)

#### Uses of Inorder

In case of _binary search trees (BST)_, Inorder traversal _gives nodes in non-decreasing order_. To get nodes of BST in non-increasing order, a variation of Inorder traversal where Inorder traversal is reversed, can be used.

#### Preorder Traversal:

> Algorithm Preorder(tree)
> > 1. Visit the root.
> > 2. Traverse the left subtree, i.e., call Preorder(left-subtree)
> > 3. Traverse the right subtree, i.e., call Preorder(right-subtree) 

#### Uses of Preorder

Preorder traversal is used to _create a copy of the tree_. Preorder traversal is also used to _get prefix expression on of an expression tree_. Please see [Polish notation](http://en.wikipedia.org/wiki/Polish_notation) to know why prefix expressions are useful.

#### Uses of Postorder

Postorder traversal is used to _delete the tree_. Please see the code for deletion of tree for details. Postorder traversal is also useful to _get the postfix expression of an expression tree_. Please see [Reverse Polish notation](http://en.wikipedia.org/wiki/Reverse_Polish_notation) to for the usage of postfix expression.

## 图的遍历 Graph Traversal

Depth First Traversal (or Search) for a graph is similar to Depth First Traversal of a tree. The only catch here is, unlike trees, graphs may contain cycles, so we may come to the same node again. To avoid processing a node more than once, we use a boolean visited array.