# Basic Data Structures

## Objectives
- To understand the abstract data types stack, queue, deque, and list.
- To be able to implement the ADTs stack, queue, and deque using Python lists.
- To understand the performance of the implementations of basic linear data structures.

## Linear Strucures
Stacks, queues, deques, and lists are examples of data collections whose items are ordered depending on how they are added or removed. Once an item is added, it stays in that position relative to the other elements that came before and came after it. Collections such as these are often referred to as **linear data structures**.

Linear structures can be thought of as having two ends. Sometimes these ends are referred to as the *left* and the *right*, or in some cases the *front* and the *rear*. You could also call them the “top” and the *bottom*.

What distinguishes one linear structure from another is the way in which items are added and removed, in particular the location where these additions and removals occur. For example, a structure might allow new items to be added at only one end. Some structures might allow items to be removed from either end.

## Stacks
A **stack** (sometimes called a *push-down stack*) is an ordered collection of items where the addition of new items and the removal of existing items always takes place at the same end. This end is commonly referred to as the *top*. The end opposite the top is known as the *base*.

The base of the stack is significant since items stored in the stack that are closer to the base represent those that have been in the stack the longest. The most recently added item is the one that is in position to be removed first. This ordering principle is sometimes called **LIFO**, or **last in, first out**. It provides an ordering based on length of time in the collection. Newer items are near the top, while older items are near the base.

One of the most useful properties of stacks can be observed as items are added and then removed. Assume you start out with a clean desktop. Now place books one at a time on top of each other. You are constructing a stack. Consider what happens when you begin removing books. The order that they are removed is exactly the reverse of the order that they were placed. Stacks are fundamentally important, as they can be used to reverse the order of items. The order of insertion is the reverse of the order of removal. The image below shows the Python data object stack as it was created and then again as items are removed. Note the order of the objects.
<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/33bb77e9-448f-4e55-8774-ae4a2068e8ce">
</p>

### The Stack Abstract Data Type
The stack abstract data type is defined by the following structure and operations. A stack is structured, as described above, as an ordered collection of items where items are added to and removed from the end called the *top*. Stacks are ordered LIFO. The stack operations are given below.

- `Stack()` creates a new stack that is empty. It needs no parameters and returns an empty stack.
- `push(item)` adds a new item to the top of the stack. It needs the item and returns nothing.
- `pop()` removes the top item from the stack. It needs no parameters and returns the item. The stack is modified.
- `peek()` returns the top item from the stack but does not remove it. It needs no parameters. The stack is not modified.
- `is_empty()` tests to see whether the stack is empty. It needs no parameters and returns a boolean value.
- `size()` returns the number of items on the stack. It needs no parameters and returns an integer.

For example, if `s` is a stack that has been created and starts out empty, then the table below shows the results of a sequence of stack operations. Under Stack Contents, the top item is listed at the far right.

Stack Operation | Stack Contents | Return Value |
| -- | :--: | :--: |
| s.is_empty() | [] | True |
| s.push(4) | [4] |  
| s.push('dog') | [4, 'dog'] |  
| s.peek() | [4, 'dog'] | 'dog'
| s.push(True) | [4, 'dog', True] |  
| s.size() | [4, 'dog', True] | 3 |
| s.is_empty() | [4, 'dog', True] | False |
| s.push(8.4) | [4, 'dog', True, 8.4] |  
| s.pop() | [4, 'dog', True] | 8.4 |
| s.pop() | [4, 'dog'] | True |
| s.size() | [4, 'dog'] | 2 |

## Queues
A **queue** is an ordered collection of items where the addition of new items happens at one end, called the *rear*, and the removal of existing items occurs at the other end, commonly called the *front*. As an element enters the queue it starts at the rear and makes its way toward the front, waiting until that time when it is the next element to be removed.

The most recently added item in the queue must wait at the end of the collection. The item that has been in the collection the longest is at the front. This ordering principle is sometimes called **FIFO, first in, first out**. It is also known as *first come, first served*.

Computer science also has common examples of queues. The image below shows a simple queue of Python data objects.
<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/4d1e08bc-17dc-41a6-888d-b1dfd87ff679">
</p>

### The Queue Abstract Data Type
The queue abstract data type is defined by the following structure and operations. A queue is structured, as described above, as an ordered collection of items which are added at one end, called the *rear*, and removed from the other end, called the *front*. Queues maintain a FIFO ordering property. The queue operations are given below.
- `Queue()` creates a new queue that is empty. It needs no parameters and returns an empty queue.
- `enqueue(item)` adds a new item to the rear of the queue. It needs the item and returns nothing.
- `dequeue()` removes the front item from the queue. It needs no parameters and returns the item. The queue is modified.
- `is_empty()` tests to see whether the queue is empty. It needs no parameters and returns a boolean value.
- `size()` returns the number of items in the queue. It needs no parameters and returns an integer.

As an example, if we assume that `q` is a queue that has been created and is currently empty, then the table below shows the results of a sequence of queue operations. The queue contents are shown such that the front is on the right. The first item enqueued was `4` so it is the first item returned by `dequeue`.

| Queue Operation | Queue Contents | Return Value |
| -- | :--: | :--: |
| q.is_empty() | [] | True |
| q.enqueue(4) | [4] |  
| q.enqueue("dog") | ['dog',4] |  
| q.enqueue(True) | [True, 'dog', 4] |  
| q.size() | [True, 'dog', 4] | 3 |
| q.is_empty() | [True, 'dog', 4] | False |
| q.enqueue(8.4) | [8.4,True, 'dog', 4] |  
| q.dequeue() | [8.4, True, 'dog'] | 4 |
| q.dequeue() | [8.4, True] | 'dog' |
| q.size() | [8.4, True] | 2 |

## Deques
A **deque**, also known as a double-ended queue, is an ordered collection of items similar to the queue. It has two ends, a front and a rear, and the items remain positioned in the collection. What makes a deque different is the unrestrictive nature of adding and removing items. New items can be added at either the front or the rear. Likewise, existing items can be removed from either end. In a sense, this hybrid linear structure provides all the capabilities of stacks and queues in a single data structure. The figure below shows a deque of Python data objects.

<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/67e42d27-f39c-4bf8-839a-344a5d98e465">
</p>

It is important to note that even though the deque can assume many of the characteristics of stacks and queues, it does not require the LIFO and FIFO orderings that are enforced by those data structures. It is up to you to make consistent use of the addition and removal operations.

### The Deque Abstract Data Type
The deque abstract data type is defined by the following structure and operations. A deque is structured, as described above, as an ordered collection of items where items are added and removed from either end, either front or rear. The deque operations are given below.

- `Deque()` creates a new deque that is empty. It needs no parameters and returns an empty deque.
- `add_rear(item)` adds a new item to the rear of the deque. It needs the item and returns nothing.
- `remove_front()` removes the front item from the deque. It needs no parameters and returns the item. The deque is modified.
- `remove_rear()` removes the rear item from the deque. It needs no parameters and returns the item. The deque is modified.
- `is_empty()` tests to see whether the deque is empty. It needs no parameters and returns a boolean value.
- `size()` returns the number of items in the deque. It needs no parameters and returns an integer.

As an example, if we assume that `d` is a deque that has been created and is currently empty, then the table below shows the results of a sequence of deque operations. Note that the contents in front are listed on the right. It is very important to keep track of the front and the rear as you move items in and out of the collection as things can get a bit confusing.

| Deque Operation | Deque Contents | Return Value |
| -- | :--: | :--: |
| d.is_empty() | [] | True |
| d.add_rear(4) | [4] |  
| d.add_rear("dog") | ['dog', 4] |  
| d.add_front("cat") | ['dog', 4, 'cat'] |  
| d.add_front(True) | ['dog', 4, 'cat', True] |  
| d.size() | ['dog', 4, 'cat', True] | 4 |
| d.is_empty() | ['dog', 4, 'cat', True] | False |
| d.add_rear(8.4) | [8.4,'dog', 4, 'cat', True] |  
| d.remove_rear() | ['dog', 4, 'cat', True] | 8.4 |
| d.remove_front() | ['dog', 4, 'cat'] | True |

## Lists
The list is a powerful, yet simple collection mechanism that provides the programmer with a wide variety of operations. However, not all programming languages include a list collection. In these cases, the notion of a list must be implemented by the programmer.

A **list** is a collection of items where each item holds a relative position with respect to the others. More specifically, we will refer to this type of list as an *unordered list*. We can consider the list as having a first item, a second item, a third item, and so on. We can also refer to the beginning of the list (the first item) or the end of the list (the last item).

### The Unordered List Abstract Data Type
The structure of an unordered list, as described above, is a collection of items where each item holds a relative position with respect to the others. Some possible unordered list operations are given below.



- `List()` creates a new list that is empty. It needs no parameters and returns an empty list.
- `add(item)` adds a new item to the list. It needs the item and returns nothing. Assume the item is not already in the list.
- `remove(item)` removes the item from the list. It needs the item and modifies the list. Raise an error if the item is not present in the list.
- `search(item)` searches for the item in the list. It needs the item and returns a Boolean value.
- `is_empty()` tests to see whether the list is empty. It needs no parameters and returns a Boolean value.
- `size()` returns the number of items in the list. It needs no parameters and returns an integer.
- `append(item)` adds a new item to the end of the list making it the last item in the collection. It needs the item and returns nothing. Assume the item is not already in the list.
- `index(item)` returns the position of item in the list. It needs the item and returns the index. Assume the item is in the list.
- `insert(pos, item)` adds a new item to the list at position `pos`. It needs the item and returns nothing. Assume the item is not already in the list and there are enough existing items to have position pos.
- `pop()` removes and returns the last item in the list. It needs nothing and returns an item. Assume the list has at least one item.
- `pop(pos)` removes and returns the item at position `pos`. It needs the position and returns the item. Assume the item is in the list.

### The Ordered List Abstract Data Type
We will now consider a type of list known as an *ordered list*. For example, if the list of integers shown above were an ordered list (ascending order), then it could be written as 17, 26, 31, 54, 77, and 93. Since 17 is the smallest item, it occupies the first position in the list. Likewise, since 93 is the largest, it occupies the last position.

The structure of an ordered list is a collection of items where each item holds a relative position that is based upon some underlying characteristic of the item. The ordering is typically either ascending or descending and we assume that list items have a meaningful comparison operation that is already defined. Many of the ordered list operations are the same as those of the unordered list.

- `OrderedList()` creates a new ordered list that is empty. It needs no parameters and returns an empty list.
- `add(item)` adds a new item to the list making sure that the order is preserved. It needs the item and returns nothing. Assume the item is not already in the list.
- `remove(item)` removes the item from the list. It needs the item and modifies the list. It will raise an error if the item is not present in the list.
- `search(item)` searches for the item in the list. It needs the item and returns a Boolean value.
- `is_empty()` tests to see whether the list is empty. It needs no parameters and returns a Boolean value.
- `size()` returns the number of items in the list. It needs no parameters and returns an integer.
- `index(item)` returns the position of an item in the list. It needs the item and returns the index. Assume the item is in the list.
- `pop()` removes and returns the last item in the list. It needs nothing and returns an item. Assume the list has at least one item.
- `pop(pos)` removes and returns the item at position `pos`. It needs the position and returns the item. Assume the item is in the list.

## Source
[Objectives](https://runestone.academy/ns/books/published/pythonds3/BasicDS/Objectives.html)

[Linear Structures](https://runestone.academy/ns/books/published/pythonds3/BasicDS/WhatAreLinearStructures.html)

[Stacks](https://runestone.academy/ns/books/published/pythonds3/BasicDS/WhatisaStack.html)

[Stack ADT](https://runestone.academy/ns/books/published/pythonds3/BasicDS/TheStackAbstractDataType.html)

[Queues](https://runestone.academy/ns/books/published/pythonds3/BasicDS/WhatIsaQueue.html)

[Queues ADT](https://runestone.academy/ns/books/published/pythonds3/BasicDS/TheQueueAbstractDataType.html)

[Deques](https://runestone.academy/ns/books/published/pythonds3/BasicDS/WhatIsaDeque.html)

[Deques ADT](https://runestone.academy/ns/books/published/pythonds3/BasicDS/TheDequeAbstractDataType.html)

[Lists](https://runestone.academy/ns/books/published/pythonds3/BasicDS/Lists.html)

[Unodered List](https://runestone.academy/ns/books/published/pythonds3/BasicDS/TheUnorderedListAbstractDataType.html)

[Ordered List](https://runestone.academy/ns/books/published/pythonds3/BasicDS/TheOrderedListAbstractDataType.html)