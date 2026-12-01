01.12.2026
Lennart Blumenthal

# Range Query Data Structures With Support for Adding or Removing Elements

This talk discusses a variety of options for data structures supporting range updates on a changing set of elements.

The first thing that comes to mind in this context are treaps.
Treaps support the following opperations:
1. We can search for elements. 
2. We can split at one element giving us a treap for all elements to its left and one treap with all elements to its right.
3. We can concatinate two treaps (put the elements of one next to the other).
4. We can maintain agregates of subtrees in each node.
5. We can update single elements, or support range updates.
6. We can binary search for some value of a function which is monotone with respect to changing the right edge of an interval.
7. They can even be made persistent.

All the above operations can be performed in expected time $\log(n)$ where $n$ is the size number of elements in the treap.

Therefore, treaps can be used in place of the following data structures. However, they may require somem more code and be slower by a constant factor.

## Range updates on the smallest $k$ Elements with element additions and deletions (where updates do not change the order of elements)

If we need to support both additions and delitions online (that is not nowing ahead of time at which positions elements will be added in the future) a treap does the job best.

However, if we only need deletions, or we already know at the beginning which elements will be added later on, we can also use segment trees.
The basic idea is to put a flag in each leaf node, which is true if the element is active and which is false if it is inactive. Building a sum combine over these, we can binary-search for the position of the $k$-th active element (for arbitrary $k$, which does not need to be known in advance). Adding removing or adding an element then only corresponds to flipping the flag in the corresponding leaf.

Depending on the exact problem, range updates may need to be handled differently. But there are two main strategies:
1. Update all elements in the range (even the inactive ones), and fix the values of the inactive ones later on. 
2. Update only the active elements.

I will not go into detail for the first case, as it very much depends on the exact problem. 
The second option can be implemented by modifying the push down procedure of the lazy propagation. The idea being, that activating/deactivating is a point and not range update. Thus, we can always push down all lazys to the element, which is about to be activated/deactivated first, and then do the activation/deactivation. The same can be achieved when using range updates for the activation/deactivation however this becomes a tiny bit more involved. 

### What happens when these range updates can reorder elements

If elements can be reordered arbitrarily, that is allowing range additions with arbitrary values this problem gets more difficult. This lies out of the scope of this talk.

Instead, we will focus on a datastructure we needed to solve a problem in the 2026 NWERC. This data structure only needs to support range additions of $+1$ to the $k$ smallest active elements. Furthermore, each element has some maximal bound, which when reached deactivates the element. 
Let's leave the latter problem for the end and tackle the first one for now. As long as our array only has distinct entries this is no problem. However, when duplicates appear, simply updating the first $k$ active elements, may make it so that the elements are no longer ordered in increasing order. 
For example:
increasing the first $k=3$ elements by one leaves us with

> [1,2,4,4,4,6]
>
> [2,3,5,4,4,6]

In this state it becomes impossible to find the smallest $k$ elements efficiently. Thus, what we do instead is updating a prefix of $i<k$ elements and another infix of $k-i$ elements. More specifically we do the following:
1. find the value of the $k$-th smallest active element. 
In the above example that is $4$
2. Find the position of the first and last active $4$.
3. Update the prefix of all active numbers less then $4$. That is $i<k$ active elements 
4. Update an infix of the last $(k-i)$ many $4$'s in the array 

Doing so lets the array stay increasing allowing us to process further queries and updates later on.
> [1,2,4,4,4,6]
>
> [2,3,4,4,5,6]

As previously mentioned, the problem from NWERC 2026 also needed us to deactivate elements once they reached some upper bound, call it $u_i$ which depends on the element $i$.

This can be done by maintaining a second segment tree, which has the values $u_i - v_i$ (where $v_i$ is the current value at position $i$). Building a min combine over this, we can find the index of any 0 if it occurs, afterwards deactivating this element in both segment trees. Obviously you can just as well maintain both combines in the same segement tree.

![image](figures/26-12-01-blackboard.jpg)