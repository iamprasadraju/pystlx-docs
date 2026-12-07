linkedlist
==========

Module: ``pystlx.containers.sequence.linkedlist``

The linked list is re-exported from ``pystlx.containers.sequence``:

.. code-block:: python

   from pystlx.containers.sequence import LinkedList

Attributes
----------

``head``
   The first node in the list, or ``None`` when the list is empty.

``tail``
   The last node in the list, or ``None`` when the list is empty.

``len``
   The number of nodes in the list.

Methods
-------

``append(data)``
   Append a value to the end of the list. Runs in O(1) time.

``build(iterable)``
   Append every value from an iterable. Runs in O(n) time.

``push(data)``
   Insert a value at the head of the list. Runs in O(1) time.

``insertat(data, index)``
   Insert a value at the given index. Runs in O(n) time.

``lpop()``
   Remove and return the value at the head. Runs in O(1) time.

``rpop()``
   Remove and return the value at the tail. Runs in O(n) time.

``deleteat(index)``
   Remove and return the value at the given index. Runs in O(n) time.

``clear()``
   Remove every node from the list.

``__iter__()``
   Iterate over the values from head to tail. Runs in O(n) time.

``__str__()``
   Return the list as an arrow-separated string, for example
   ``1 -> 2 -> 3``.
