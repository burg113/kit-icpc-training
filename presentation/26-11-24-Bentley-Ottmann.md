24.11.2026
Lennart Blumenthal

# Bentley-Ottmann

Given are $n$ line segments in the 2-D Plane. The Bentley-Ottmann algorithm can count the number of pairs of segments which intersect each other in time $O((n + k) \cdot \log(n))$. It can also enumerate all intersecting pairs in the same runtime.

The basic idea behind the algorithm is a simple sweepline. We sweep in one coordinate, say left to right, and maintain all the line segments that intersect the sweepline ordered by the height at which they intesect the line. This can be maintained in some sorted tree structure like a treep or an std::set in c++. The only updates we have to make is when:
1. the sweep reaches an x-coordinate at which a new line segment starts/ a line segment ends.
2. the sweep reaches a position at which 2 lines intersect.

In the first case we simply need to add a new line to some computed position in our datastructure. For the second kind of event, we need to swap two adjacent elements in the data structure.

We also need to worry about efficiently knowing when one of the two events occurs. 
The start and end coordinates of the line segments can be sorted before the start of the sweep, and we can maintain a pointer to the current event, increasing it once an event was processed.
For the second kind of idea the main idea of the Bentley-Ottmann algorithm comes into play. During our sweep, at any point in time, the next line segment intersection (unless an event of type 1 comes before it) will be between two lines which are adjacent in our data structure.
Therefore, we can precompute these intersection coordinates for all pairs of lines and maintain them in a sorted manner, so we can pointer along them. When updating the data structure (adding a new line, removing a line, or swapping two adjacent lines), we only get a constant number of new neighboring pairs, so we can simply calculate these new intersection points and insert them into our list of sorted events (using e.g. a std::set for this list).

However, despite this simple theoretic explanation the implementation of the datastructure gets quite problematic. Below is a non-exaustive list of some of the most relevant onces.

1. Maintaining our y-cordinates in a std::set gets a bit complicated as the order of elements may change. This can be done with a custom comparator, which captures global context, however a lot of caution should be taken to not violate any properties of the relation used by the set. For example changing the order of two elements which are in the set, will break it. One would instead have to remove on of the effected elements, then change the comparator and then reinsert it.
2. Multiple events may occur at the same point in time in the sweepline. One has to pay attention to doing them in the right order.
3. Handling cases where 3 or more lines intersect in the same point get tricky.
4. Vertical line segments, may cause problems. 
5. I am not aware of any floating point implementation, which does not break in edge cases. Instead one needs fractions of large integers (usually $(max\_coordinate)^4$), requireing int128 or even big-int implementations in c++.

![image](figures/26-11-24-blackboard.jpg)

