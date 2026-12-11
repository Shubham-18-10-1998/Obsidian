# Introduction
- Find the best solution at each step and hen move forward.
- Choose local optimum solution which leads to global optimal solution.
- 

# Problems -
- [Maximum Number of Operations to Move Ones to the End](https://leetcode.com/problems/maximum-number-of-operations-to-move-ones-to-the-end/)
	- Approach : Count number of ones before a zero. Once zero encountered increment res by numOnes encountered so far. The reason is cause if ones at end without zero no operation possible to shift back .
- [Jump Game](https://leetcode.com/problems/jump-game/)
	- Initial Approach : Finding if a 0 is encountered, and then returning false.
	- Problem with approach : You could have possibly jumped past the index of 0.
	- Approach : Find the max index you can reach at every index which is max(ind, i + num(i)). That way we can track whats the max index we can reach. Condition breaks when we have an index in array which is greater than max_index.
	- Learnings : 
		- Check if the current stage is reachable first 
	- Status : Solved
- [Rabbits in Forest](https://leetcode.com/problems/rabbits-in-forest/)
	- Approach : Maintain count for each answer. For minimum the number of rabbits of same color can be (answer+1). Hence we use ceiling to find number of groups for each answer and that to res.
	- Learning : 
		- Ceiling : if (rem == 0) , then x/y or else (x/y) + 1
		- (int) Math.ceil((double) dividend / divisor)
	- Status : Solved
- [Non-overlapping Intervals](https://leetcode.com/problems/non-overlapping-intervals/)
	- Approach : Sort the 2-D array by making pairs
	- Learning : 
		- Sort based on end points because that we are shifting intervals left most to be able to add more towards the right. This logic is what makes minimum removals possible.
		- Arrays.sort(intervals, (a, b) -> a[1] - b[1]);
	- Status : Unsolved
- [Partition Labels](https://leetcode.com/problems/partition-labels/)
	- Approach : Was maintaining two maps start and end map, but that isnt needed
	- Learning : 
		- Need only end map to be able to find an intervals possible last index. If we get to max index, then we can create a partition.
	- Status : Unsolved
- [Jump Game II](https://leetcode.com/problems/jump-game-ii/)
	- Initial Approach : Use a stepCount and maxReach to see where we can reach. However this leads to wrong step-count and optimisation as for each step we need the minimum steps needed to reach there.
	- Approach : 
		- Use dp[] to keep track of min steps needed to reach a particular index. and ultimately return dp[n-1].
		- We use the dp to update the cost only for indeices that are greater than prevMaxIndex and <= curMaxIndex. this updates every value only once. and we return as soon as curMaxIndex >= n-1.
		- Or instead of array i can use two variables, curCostEnd and nextCostEnd. We update the nextCostEnd for the currentIndex. then we see if from currentIndex we are avle to reach end then we return cost+1. finally we check if i = curCostEnd, then curCostEnd becomes nextCostEnd.
	- Learnings : 
		- Since all possibilities needed we need to use dp.
	- Status : Solved.
- [Assign Cookies](https://leetcode.com/problems/assign-cookies/)
	- Approach : Sort both the greed and size arrays. Then use two pointer to iterate the two arrays in parallel. if greed is less that size, use the cookie or keep moving forward. Sice its sorted that cookie isn't useable in any other case too.
	- Learnings : Even in the case of running through size array to find cookie, once we find the cookie, we have to raise index of j as now that cookie has been used.
	- Status : Solved
- [Minimum Cost to Acquire Required Items](https://leetcode.com/problems/minimum-cost-to-acquire-required-items/)
	- Concepts : #Greedy 
	- Approach : 
		- First we see if cost1 + cost2 is greater than cost both, then accordingly we use costBoth or individual costs for the min items requirement among the two. Then we reduce the needs by the amount already supplied.
		- Then for the subsequent needs, we use the logic of having minimum of costBoth or individual cost times the item.
	- Status : Solved
- [Lemonade Change](https://leetcode.com/problems/lemonade-change/)
	- Concepts : #Greedy 
	- Approach : We use a counter for 5 and 10 respectively to keep track of how many notes we have of that denomination. Then for each payment we first increase the counter of that bill for 5 and 10. As we cant pay change with 20, we don't need to keep a counter of that. At any instance if change is not possible we return false, or else if whole array is traversed we return true.
	- Learnings:
		- Variable names cant start with numbers.
		- Also for 20 change remember the edge case that instead of 5 and 10, we can also use 2 5 notes as fallback to provide change.
	- Status : Solved
- [Fractional Knapsack](https://www.geeksforgeeks.org/problems/fractional-knapsack-1587115620/1)
	- Concepts : #Greedy 
	- Approach : We use a maxHeap to keep the values based on their unitary value, and we keep popping the values . The heap contains total weight and unitCost, where it sorted based on unitCost. Thus we pop the value, add the total money seeing if available weight is less than cur weight cause then its remaining weight into unit cost or else current weight into unit cost. 
	- Learnings : 
		- MaxHeap uses offer or add, while map uses put.
	- Status : Solved
- [Activity Selection](https://www.geeksforgeeks.org/problems/activity-selection-1587115620/1)
	- Concepts: #Greedy 
	- Approach : We maintain a minHeap of Interval(start[i], end[i]), which is sorted by start[i] and then in case of ties, sorted by interval Length (end[i] - start[i]). This helps us procure them, and when we encounter a meeting with an earlier ending time, we replace current with this one as this leaves more room for future activities. However if we get a cur with. starting > cur.end(), then we increase counter, and make this the current.
	- Learnings : 
		- Interval::start is method reference, however if we want to compare the difference or some operation, we have to use the lamda version of Interval x -> x.end() - x.start()
	- Status : Solved
- [Insert Interval](https://leetcode.com/problems/insert-interval/)
	- Concepts : #Greedy 
	- Approach : We create a new array, and then add values to it if there is no overlap, and if there is overlap, then for the first overLap, we update mergeInterval start to be min of newInterval[0] and intervals[i][0], and then while the current end >= to intervals[i][0], and i < n we keep making the mergeInterval[1] = Math.max(mergeInterval[1], intervals[i][1]). There are also edge cases if there are no overlaps, then we add the newInterval accordingly in the middle where the end is smaller than the start. and update a boolean so we don't keep adding it again and again. Then there is also the case if the newIntervals wasn't added till the end of traversal of intervals, then we just add it to the end.
	- Learnings : 
		- to convert List of int[] to int[][] we use result.toArray(new int[0][]);
	- Status : Solved
- [Minimum Platforms](https://www.geeksforgeeks.org/problems/minimum-platforms-1587115620/1)
	- Concepts : #Greedy #Two-Pointer 
	- Approach: 
		- Heap Approach : We add all the trains arr and departure to a heap as a pair sorted based on arrival and then departure. We then maintain a second heap wchi is sroted based on departure time. We transfer the trains from minHeap to other heap based on if curTrains heap.peek().departure is < the cur.arrival, then the train can go to that platform, or else we assign it a new platform and it to curTrains. The maximum Platform is the max sizer of the curHeap encountered.
		- Two-Pointer Approach : We sort the two arrays separately. Since dep[i] >= arr[i], we cannot process a departure unless its arrival has also been processed already. So that means till the train arrives, other trains cannot use its departure, hence it works.
	- Status : Solved
- [Shortest Job First](https://takeuforward.org/practice/dsa/shortest-job-first?source=strivers-a2z-dsa-sheet&category=scheduling-and-interval-problems&sidebar=0)
	- Concepts : #Greedy 
	- Approach : We sort the array so the shortest duration jobs are done first. And then we use a totalWait and wait variable to calculate the wait for a given index, and then add it to total wait. Then we do totalWait/bt.length to get the result.
	- Learnings : Instead of storing the values, we can just use cumulative variables.
	- Status : Solved
- [Job Sequencing Problem](https://www.geeksforgeeks.org/problems/job-sequencing-problem-1587115620/1)
	- Concepts : #Greedy #PriorityQueues 
	- Approach : We maintain a priorityQueue for all jobs sorted by ascending order of deadline and descending order of profits in case of ties. Then we also a maintain a processed job priorityQueue sorted by profits. This way if we encounter a job which cannot be processed we see if the current cheapest profit job has profit less than the current one, we replace it with the current job to maximise the profit.
	- Learnings : 
		- We cant just sort the jobs in the first priorityQueue and use it cause we need to remove a current job for a more profitable one, and hence we need the second priorityQueue. Also since the jobs are sorted by time, then current job dealine >= current number of jobs which we handle to replace by removing one to get the current time < deadline and then processing it.
		- Also when we want one ascending and other descending, we have to put the reversed part inside another comparator which is reversed, or else the whole thing gets reversed.
	- Status : Solved
- [Valid Parenthesis String](https://leetcode.com/problems/valid-parenthesis-string/)
	- Concepts : #Greedy #Stack 
	- Approach :
		- Using Stack : We use two stacks one for open brackets, and one for stars and push the index of them into the stack when encountered. Since the stars should be after the open brackets to balance, we prioritise removing the brackets first. If no brackets are available then we use the stars and if they are also not available, then we return false immediately. After the loop on the strings, we pop see if the star index >= bracketIndex on top of the stack, then we pop both or else it will be imbalanced and we return false.
		- Using range of possibility : We maintain a minimumOpen and maximumOpen counter which represents the maximumOpens where if a star is encountered i treat it as a ( and for minimumOpen is treat as a ). For ( both counts increase and for a ) both counts decrease. minimumOpen is represented by Math.max(0, minimumOpen-1) where reduced cause it signifies changing a previous ) to a blank or an open one. Now if it anytime maximumOpen < 0 then we return false, cause then a balance isn't possible. And for a validString, minimumOpen == 0
	- Learnings : 
		- We need to keep track of the index cause first star and then ( isnt valid and that can be resolved only with indices.
	- Status : Solved
-  [Candy](https://leetcode.com/problems/candy/)
	- Concepts : #Greedy #PriorityQueues #Maps 
	- Approach : 
		- O(nLog(n)) : We create a map of index,Node and minHeap or Nodes based on the rating. Then we process the nodes from the minHeap and accordingly allot the candies to the current if its rating is more than the neighbours. We get the updates nodes by putting them into map when candies are upgraded and using them when we evaluate the current Node. Since all nodes are sorted one rating, a current node is its getting upgraded based on older nodes with lower rating, then they already have their final value for candies, and hence we can use it. Finally we iterate the map to add the number of candies.
		- O(n) approach : We first do a right pass where we try allocating candies based on left neighbour, if ratings[i+1] > ratings[i], then candies[i+1] = candies[i] + 1. Now we do a left pass based on right neighbour, where we see if ratings[i-1] > ratings[i], then candies[i-1] = Math.max(candies[i-1], candies[i]+1). This satisfies if you had previously given more candies already to satisfy left Neighbour condition than currently needed for current pass based on right Neighbour.
	- Status : Solved

  

  

https://leetcode.com/problems/walking-robot-simulation/description/ 

  

https://leetcode.com/problems/score-after-flipping-matrix/description/