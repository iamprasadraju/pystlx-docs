General Tree
=============

.. note::
    These are rough notes (will be update into structured docs later)


**General Tree:** a basic tree with no rules any node (parent, root, childs)
can have any number of children - in my perspective a fancy linked list.

I can think of a few ways to implement this:

1. **Fixed number of children:** We need to know how many child nodes a node will have before building the tree. This number must be assigned to the `Node`.

2. **Dynamic list:** A slightly better approach would be to store child nodes in a list (dynamic list). However, this can be memory- and time-inefficient due to reallocations and rebuilding when the list grows.

3. **First-child, next-sibling representation:** The best approach I can think of (this idea came from understanding memory representation and layout each pointer holds one reference at a time).

   Each node should have one child pointer and one sibling pointer. The reason I call it a fancy linked list is that nodes are connected through pointers, just like a linked list.

   .. code:: python
      :number-lines:

      class Node:
        def __init__(self, data):
          self.data = data
          self.child = None
          self.sibling = None

Interface
^^^^^^^^^

@property : root -> return data in root node
