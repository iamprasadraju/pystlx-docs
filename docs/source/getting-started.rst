Getting Started
===============

PySTLx provides data structures that Python's standard library does not offer
as dedicated, ready-to-use containers. The first container is a singly linked
list.

Your First Linked List
----------------------

Import the container and create an empty list:

.. code-block:: python

   from pystlx.containers.sequence import LinkedList

   numbers = LinkedList()

Append values to the end of the list:

.. code-block:: python

   numbers.append(1)
   numbers.append(2)
   numbers.append(3)

Building from an Iterable
-------------------------

Use ``build`` to append every value from an iterable:

.. code-block:: python

   letters = LinkedList()
   letters.build(["a", "b", "c"])

Inserting Values
----------------

``push`` inserts at the head in constant time. ``insertat`` inserts at a
specific index in linear time.

.. code-block:: python

   numbers.push(0)
   numbers.insertat(99, 2)

After these operations, ``numbers`` contains ``0 -> 1 -> 99 -> 2 -> 3``.

Reading Values
--------------

Iterate over the list, inspect its length, or print its string
representation:

.. code-block:: python

   print(numbers.len)
   print(numbers)

   for value in numbers:
       print(value)

Removing Values
---------------

Pop from either end, delete at an index, or clear the entire list:

.. code-block:: python

   numbers.lpop()
   numbers.rpop()
   numbers.deleteat(1)
   numbers.clear()

Complexity
----------

- ``append`` and ``push`` run in O(1) time.
- ``lpop`` runs in O(1) time.
- ``rpop``, ``insertat``, and ``deleteat`` run in O(n) time.
- Iterating over the list runs in O(n) time.
