Reviewing the problem statement couple of solutions came to my mind.

**Array Implementation: Sorting the given array of size 32K and then applying the Interval Binary Search approach for the range queries.**

Preprocessing: Sort the Array which would take O(nlogn) and O(n) space complexity for storing the data-points. This will be done one time in creating container and will be stored in-memory. Along with this, create an array to keep track of indices as after sorting the order of elements would be changed . Space Complexity O(n)
Query: I need to identify the nearest elements to the toValue and fromValue of the Range Query. Apply the interval binary search to get the indices of the elements, this would take O(logn). Once you have the indices range we can search in the indices array to find all the next indices in the range
Preprocessing : O(nlogn) Search query : O(logn)

**BST Implementation: Building the binary search tree cum hybrid interval tree of the given array of size 32K and then perform depth search search for the range queries. Here we optimize the tree walk by maintaining an extra element with each tree node i.e. max value of the tree rooted at the node.**

Preprocessing: Build a binary search tree and maintain the max value at each node, max value will the maximum element of the subtree, Time complexity O(nlogn) and Space complexity O(3n) == O(n) because we have to store key, value, max value with each node.
Query: Walk the tree in such a manner that if the node element falls under the given range then walk both branches, otherwise visit one branch. The max value stored in each node will further optimize the walks. Time complexity O(2logn) == O(logn)
Preprocessing : O(nlogn) Search query : O(logn)

Both the above approach are almost identical in space and time-complexity, I choose to implement it via the first approach. Since the total size of the array is maximum 32K, it would take log(32k) base 2 i.e. 15 comparisons to search the elements in the range-query, and this will be guaranteed for Array implementation, but not in Tree because Tree may not be complete balanced.

***

** ANOTHER IDEA** Other few thoughts that came in my mind were related to hashing the entire dataset rather than chunking in 32k blocks, the hashing will be done on optimized salary ranges (use frequency distribution to find the most optimized salary ranges). We can use a kdtree to store maximum range at root, and each node can have 10 children so that in each tree level we divide the salary range in 10 discreet groups. This way, we can reach a salary range of 0-100 in just 4 levels (assuming the maximum salary to be 1 million) making the number of leaves 10,000. All internal nodes and leaves will have direct reference to elements and their ids belonging to the range at the node. All of this will be done in pre-processing. While searching, we will divide the range in such a way that we look the less number of biggest range nodes and smaller boundary nodes. For e.g. to find between 64050 to 92585; this can be done by reaching 4 buckets: [64k-65k ; walk] [65k-90k ; full] [90k-91k ; full] [91k-92k ; full] [92-93k ; walk], the first and last bucket will be needed to be walked (O(logn) if sorted). In this case, effectively, the searches can be done in almost unit time. Walk the tree : 4 (4 levels) Decide all buckets : x (independent on n) Walk first and last bucket : 2 log(k) (k <<< n) Though the search time is less tha O(logn), the pre-processing space complexity is huge, because there are multiple reference to same element (in different buckets).





