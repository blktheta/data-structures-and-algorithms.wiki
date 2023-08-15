# Sorting 

## Objectives
- To be able to explain and implement selection sort, bubble sort, merge sort, quick sort, insertion sort, and Shell sort.

## Sorting
Sorting is the process of placing elements from a collection in some kind of order. For example, a list of words could be sorted alphabetically or by length. A list of cities could be sorted by population, by area, or by zip code.

There are many, many sorting algorithms that have been developed and analyzed. This suggests that sorting is an important area of study in computer science. Sorting a large number of items can take a substantial amount of computing resources. Like searching, the efficiency of a sorting algorithm is related to the number of items being processed.

## The Bubble Sort
The **bubble sort** makes multiple passes through a list. It compares adjacent items and exchanges those that are out of order. Each pass through the list places the next largest value in its proper place. In essence, each item bubbles up to the location where it belongs.

The image below shows the first pass of a bubble sort. The shaded items are being compared to see if they are out of order. If there are *n* items in the list, then there are *n - 1* pairs of items that need to be compared on the first pass. It is important to note that once the largest value in the list is part of a pair, it will continually be moved along until the pass is complete. The number of comparisons is *O(n^2)*.

<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/5ebeb9a8-7388-4324-8246-91dcc9eab520">
</p>

A bubble sort is often considered the most inefficient sorting method since it must exchange items before the final location is known. A bubble sort can be modified to stop early if it finds that the list has become sorted, often referred to as the **short bubble**.

## The Selection Sort
The **selection sort** improves on the bubble sort by making only one exchange for every pass through the list. In order to do this, a selection sort looks for the largest value as it makes a pass and, after completing the pass, places it in the proper location. As with a bubble sort, after the first pass, the largest item is in the correct place. After the second pass, the next largest is in place. This process continues and requires *n - 1* passes to sort *n* items, since the final item must be in place after the *(n - 1)*-th pass.

The image below shows the entire sorting process for the selection sort. On each pass, the largest remaining item is selected and then placed in its proper location. The first pass places 93, the second pass places 77, the third places 55, and so on. 

<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/7e9f78ae-35e8-4e29-8bef-d3096e9c4450">
</p>

You may see that the selection sort makes the same number of comparisons as the bubble sort and is therefore also *O(n^2)*. However, due to the reduction in the number of exchanges, the selection sort typically executes faster in benchmark studies.

## The Insertion Sort
The **insertion sort**, although still *O(n^2)*, works in a slightly different way. It always maintains a sorted sublist in the lower positions of the list. Each new item is then inserted back into the previous sublist such that the sorted sublist is one item larger. The image below shows the insertion sorting process. The shaded items represent the ordered sublists as the algorithm makes each pass.

<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/ef88ab78-b6fb-451c-8276-c97e4b0d7223">
</p>

We begin by assuming that a list with one item (position *0*) is already sorted. On each pass, one for each item 1 through *n - 1*, the current item is checked against those in the already sorted sublist. As we look back into the already sorted sublist, we shift those items that are greater to the right. When we reach a smaller item or the end of the sublist, the current item can be inserted.

## The Shell Sort
The **Shell sort**, sometimes called the *diminishing increment sort*, improves on the insertion sort by breaking the original list into a number of smaller sublists, each of which is sorted using an insertion sort. The unique way that these sublists are chosen is the key to the Shell sort. Instead of breaking the list into sublists of contiguous items, the Shell sort uses an increment *i*, sometimes called the **gap**, to create a sublist by choosing all items that are *i* items apart.

This can be seen in the first image below. This list has nine items. If we use an increment of three, there are three sublists, each of which can be sorted by an insertion sort. After completing these sorts, we get the list shown in the second image. Although the list shown in the second image is not completely sorted, something very interesting has happened. By sorting the sublists, we have moved the items closer to where they actually belong.

<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/42019883-4622-4694-aac5-a599a54d1bdf">
</p>
<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/0e034b82-0a5f-4a25-a7a1-355b258cb440">
</p>

The third image shows a final insertion sort using an increment of one—in other words, a standard insertion sort. Note that by performing the earlier sublist sorts, we have now reduced the total number of shifting operations necessary to put the list in its final order. For this case, we need only four more shifts to complete the process.

<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/b74f739b-0fd0-48cc-a1a3-af5f92633985">
</p>

Although a general analysis of the Shell sort is well beyond the scope of this text, we can say that it tends to fall somewhere between *O(n)* and *O(n^2)*.

## The Merge Sort
We now turn our attention to using a divide and conquer strategy as a way to improve the performance of sorting algorithms. The first algorithm we will study is the **merge sort**. Merge sort is a recursive algorithm that continually splits a list in half. If the list is empty or has one item, it is sorted by definition (the base case).

If the list has more than one item, we split the list and recursively invoke a merge sort on both halves. Once the two halves are sorted, the fundamental operation, called a **merge**, is performed. Merging is the process of taking two smaller sorted lists and combining them together into a single sorted new list.

The first image shows our familiar example list as it is being split by merge sort. The second image shows the simple lists, now sorted, as they are merged back together.

<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/5da1204f-95b4-4ba8-8328-78abdd32d61a">
</p>
<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/47ff2ca8-3427-4c4b-b3d3-a4f677bfdbd1">
</p>

In order to analyze the merge sort, we need to consider the two distinct processes that make up its implementation. First, the list is split into halves. We already computed (in a binary search) that we can divide a list in half *log n* times where *n* is the length of the list. The second process is the merge. Each item in the list will eventually be processed and placed on the sorted list. A merge sort is an *O(n log n)* algorithm.

## The Quick Sort
The **quicksort** uses divide and conquer to gain the same advantages as the merge sort, while not using additional storage. As a trade-off, however, it is possible that the list may not be divided in half. When this happens, we will see that performance is diminished.

A quicksort first selects a value, which is called the **pivot value**. Although there are many different ways to choose the pivot value, we will simply use the first item in the list. The role of the pivot value is to assist with splitting the list. The actual position where the pivot value belongs in the final sorted list, commonly called the **split point**, will be used to divide the list for subsequent calls to the quicksort.

The **partition** process will happen next. It will find the split point and at the same time move other items to the appropriate side of the list, either less than or greater than the pivot value. Partitioning begins by locating two position markers — let’s call them *left mark* and *right mark* — at the beginning and end of the remaining items in the list (positions 1 and 8 in the image below). The goal of the partition process is to move items that are on the wrong side with respect to the pivot value while also converging on the split point.

<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/a5989368-6082-4020-9241-239e045596bd">
</p>

We begin by incrementing *left mark* until we locate a value that is greater than the pivot value. We then decrement *right mark* until we find a value that is less than the pivot value. At this point we have discovered two items that are out of place with respect to the eventual split point. For our example, this occurs at 93 and 20. Now we can exchange these two items and then repeat the process again.

At the point where *right mark* becomes less than *left mark*, we stop. The position of *right mark* is now the split point. The pivot value can be exchanged with the contents of the split point and the pivot value is now in place. In addition, all the items to the left of the split point are less than the pivot value, and all the items to the right of the split point are greater than the pivot value. The list can now be divided at the split point and the quicksort can be invoked recursively on the two halves.

<p align="center">
<img src="https://github.com/blktheta/data-structures-and-algorithms/assets/123565866/72e7ba90-a2d7-4018-bdcb-e261c31f00f5">
</p>

If the partition always occurs in the middle of the list, there will again be *log n* divisions. In order to find the split point, each of the items needs to be checked against the pivot value. The result is *n log n*. In addition, there is no need for additional memory as in the merge sort process.

Unfortunately, in the worst case, the split points may not be in the middle and can be very skewed to the left or the right, leaving a very uneven division. In this case, the result is an *O(n^2)* sort with all of the overhead that recursion requires.

## Source
[Objectives](https://runestone.academy/ns/books/published/pythonds3/SortSearch/Objectives.html)

[Sorting](https://runestone.academy/ns/books/published/pythonds3/SortSearch/sorting.html)

[Bubble Sort](https://runestone.academy/ns/books/published/pythonds3/SortSearch/TheBubbleSort.html)

[Selection Sort](https://runestone.academy/ns/books/published/pythonds3/SortSearch/TheSelectionSort.html)

[Insertion Sort](https://runestone.academy/ns/books/published/pythonds3/SortSearch/TheInsertionSort.html)

[Shell Sort](https://runestone.academy/ns/books/published/pythonds3/SortSearch/TheShellSort.html)

[Merge Sort(https://runestone.academy/ns/books/published/pythonds3/SortSearch/TheMergeSort.html)

[Quick Sort](https://runestone.academy/ns/books/published/pythonds3/SortSearch/TheQuickSort.html)