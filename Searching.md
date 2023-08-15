# Searching

## Objectives
- To be able to explain and implement sequential search and binary search.
- To understand the idea of hashing as a search technique.
- To understand the map abstract data type.
- To implement the map abstract data type using hashing.

## Searching
Searching is the algorithmic process of finding a particular item in a collection of items. A search typically returns either `True` or `False` when queried on whether an item is present. On occasion a search may be modified to return where the item is found. For our purposes here, we will simply concern ourselves with the question of membership.

In Python, there is a very easy way to ask whether an item is in a list of items. We use the `in` operator.

```python
15 in [3, 5, 2, 4, 1]
# False
3 in [3, 5, 2, 4, 1]
# True
```

## The Sequential Search
When data items are stored in a collection such as a list, we say that they have a linear or sequential relationship. Each data item is stored in a position relative to the others. In Python lists, these relative positions are the index values of the individual items. Since these index values are ordered, it is possible for us to visit them in sequence. This process gives rise to our first search technique, the **sequential search**.

The figure below shows that if we start at the first item in the list and move from item to item, we follow the underlying sequential order until we either find what we are looking for or run out of items, which would mean the item we were searching for was not present.

<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/1863bcba-21fb-4e5a-a694-9f838b6143a1">
</p>

### Analysis of Sequential Search
To analyze searching algorithms, we need to decide on a basic unit of computation. Recall that this is typically the common step that must be repeated in order to solve the problem. For searching, it makes sense to count the number of comparisons performed. Each comparison may or may not discover the item we are looking for. In addition, we make another assumption here. The list of items is not ordered in any way.

The items have been placed randomly into the list. In other words, the probability that the item we are looking for is in any particular position is exactly the same for each position of the list.

| Case | Best Case | Worst Case | Average Case |
| :-- | :--: | :--: | :--: |
| item is present | 1 | *n* | *n/2*  
| item is not present | *n* | *n* | *n* |

Note that in the best case we might discover that the item is not in the list by looking at only one item. On average, we will know after looking through only *n/2* items. However, this technique is still *O(n)*.

## The Binary Search
It is possible to take greater advantage of the ordered list if we are clever with our comparisons. In the sequential search, when we compare against the first item, there are at most *n - 1* more items to look through if the first item is not what we are looking for. Instead of searching the list in sequence, a **binary search** will start by examining the middle item. If that item is the one we are searching for, we are done. If it is not the correct item, we can use the ordered nature of the list to eliminate half of the remaining items. If the item we are searching for is greater than the middle item, we know that the entire first (left) half of the list as well as the middle item can be eliminated from further consideration. The item, if it is in the list, must be in the second (right) half.

We can then repeat the process with the left half. Start at the middle item and compare it against what we are looking for. Again, we either find it or split the list in half, therefore eliminating another large part of our possible search space. The image below shows how this algorithm can quickly find the value 54.

<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/cba16a61-da79-408f-a15f-b444b28623c2">
</p>

### Analysis of Binary Search
To analyze the binary search algorithm, we need to recall that each comparison eliminates about half of the remaining items from consideration. What is the maximum number of comparisons this algorithm will require to check the entire list? If we start with *n* items, about *n/2* items will be left after the first comparison. After the second comparison, there will be about *n/4*. Then *n/8*, *n/16*, and so on.

| Comparisons | Approximate Number of Items Left |
| :-- | :--: |
| 1 | *n/2* | 
| 2 | *n/4* | 
| 3 | *n/8* |
| ... |
| *i* | *n/2^i* |

Solving for *i* gives us *i = log n*. The maximum number of comparisons is logarithmic with respect to the number of items in the list. Therefore, the binary search is *O(log n)*.

## Hashing
In this section we will attempt to go one step further by building a data structure that can be searched in *O(1)* time. This concept is referred to as **hashing**.

A **hash table** is a collection of items which are stored in such a way as to make it easy to find them later. Each position of the hash table, often called a **slot**, can hold an item and is named by an integer value starting at 0. For example, we will have a slot named 0, a slot named 1, a slot named 2, and so on. Initially, the hash table contains no items so every slot is empty. We can implement a hash table by using a list with each element initialized to the special Python value `None`. The image below shows a hash table of size *m = 11*. In other words, there are *m* slots in the table, named 0 through 10.

<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/b7017b25-d6a4-4403-92a2-c55b3c53859b">
</p>

The mapping between an item and the slot where that item belongs in the hash table is called the **hash function**. The hash function will take any item in the collection and return an integer in the range of slot names between 0 and *m - 1*.

Assume that we have the set of integer items 54, 26, 93, 17, 77, and 31. Our first hash function, sometimes referred to as the *remainder method*, simply takes an item and divides it by the table size, returning the remainder as its hash value *(h(item) = item % 11)*. The table below gives all of the hash values for our example items. Note that this remainder method (modulo) will typically be present in some form in all hash functions since the result must be in the range of slot names.

| Item | Hash Value |
| -- | :--: |
| 54 | 10 |
| 26 | 4 |
| 93 | 5 |
| 17 | 6 |
| 77 | 0 |
| 31 | 9 |

Once the hash values have been computed, we can insert each item into the hash table at the designated position. Note that 6 of the 11 slots are now occupied. This is referred to as the **load factor**, *number_of_items/table_size*.

<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/fe0d1494-4255-4910-8dcc-a9957d2d310b">
</p>

Now when we want to search for an item, we simply use the hash function to compute the slot name for the item and then check the hash table to see if it is present. This searching operation is *O(1)* since a constant amount of time is required to compute the hash value and then index the hash table at that location.

You can probably already see that this technique is going to work only if each item maps to a unique location in the hash table. For example, if the item 44 had been the next item in our collection, it would have a hash value of 0. According to the hash function, two or more items would need to be in the same slot. This is referred to as a **collision** (it may also be called a *clash*).

### Hash Functions
Given a collection of items, a hash function that maps each item into a unique slot is referred to as a **perfect hash function**. If we know the items and the collection will never change, then it is possible to construct a perfect hash function. Unfortunately, given an arbitrary collection of items, there is no systematic way to construct a perfect hash function.

The goal is to create a hash function that minimizes the number of collisions, is easy to compute, and evenly distributes the items in the hash table. To that end, there are a number of common ways to extend the simple remainder method. We will consider a few of them here.

The **folding method** for constructing hash functions begins by dividing the item into equal-sized pieces (the last piece may not be of equal size). These pieces are then added together to give the resulting hash value. For example, if our item was the phone number 436-555-4601, we would take the digits and divide them into groups of 2 (43, 65, 55, 46, 01). After the addition, *43 + 65 + 55 + 46 + 01*, we need to perform the extra step of dividing by 11 and keeping the remainder. In this case *210 % 11* is 1, so the phone number 436-555-4601 hashes to slot 1. 

Another numerical technique for constructing a hash function is called the **mid-square method**. We first square the item, and then extract some portion of the resulting digits. For example, if the item were 44, we would first compute *44^2 = 1936*. By extracting the middle two digits, 93, and performing the remainder step, we get 5 *(93 % 11)*.

### Collision Resolution
When two items hash to the same slot, we must have a systematic method for placing the second item in the hash table. This process is called **collision resolution**. One method for resolving collision is to look into the hash table and try to find another open slot to hold the item that caused the collision. 

A simple way to do this is to start at the original hash value position and then move in a sequential manner through the slots until we encounter the first slot that is empty. Note that we may need to go back to the first slot (circularly) to cover the entire hash table. This collision resolution process is referred to as **open addressing** in that it tries to find the next open slot or address in the hash table. By systematically visiting each slot one at a time, we are performing an open addressing technique called **linear probing**.

A disadvantage to linear probing is the tendency for **clustering**; items become clustered in the table. This means that if many collisions occur at the same hash value, a number of surrounding slots will be filled by the linear probing resolution. This will have an impact on other items that are being inserted.

One way to deal with clustering is to extend the linear probing technique so that instead of looking sequentially for the next open slot, we skip slots, thereby more evenly distributing the items that have caused collisions. The general name for this process of looking for another slot after a collision is **rehashing**.

## Source
[Objectives](https://runestone.academy/ns/books/published/pythonds3/SortSearch/Objectives.html)

[Searching](https://runestone.academy/ns/books/published/pythonds3/SortSearch/searching.html)

[Sequential Search](https://runestone.academy/ns/books/published/pythonds3/SortSearch/TheSequentialSearch.html)

[Binary Search](https://runestone.academy/ns/books/published/pythonds3/SortSearch/TheBinarySearch.html)

[Hashing](https://runestone.academy/ns/books/published/pythonds3/SortSearch/Hashing.html)

