# Introduction
The need arises by reducing the repetitive work. For eg. - In max sum in sub-array of size k, if the problem is handled by Brute Force, we can run two loops, i goes from 0 to n and j goes from i to i+k, however when we are adding these numbers up, between two consecutive iterations, the addition of k-1 numbers is being repeated. These is solved by using the sliding window approach.

# Identification 
- Will be a question for an array or string
- The requirement will be a continuous subsection of the whole, ie. sub-array / sub-string.
- Largest / Maximum / Smallest / Minimum will be asked.
- Window Size : 
	- Fixed Size Window - We are given the window size, and then find max/min value accordingly.
	- Variable Window Size - Here we are given a condition for which we have to find the largest or smallest window size. eg. Find the size of largest/smallest window in sub-array with sum 5. 

# Problems
## Fixed Size Window :
Here the condition is the window size, hence we maintain it constantly and try maximising or minimising something within that window.
### General Format :
![[Pasted image 20250731222239.png]]
Problems -
- [Max Sum Subarray of size K](https://www.geeksforgeeks.org/problems/max-sum-subarray-of-size-k5313/1)
- [First negative in every window of size k](https://www.geeksforgeeks.org/problems/first-negative-integer-in-every-window-of-size-k3345/1) : 
	- Learning : Check if the queue is empty or else it can behave in unexpected manner causing the code to crash.
- [Count Occurences of Anagrams](https://www.geeksforgeeks.org/problems/count-occurences-of-anagrams5839/1)
	- Learning : Using a count for the size of map to not have to iterate the whole map to keep track of how many characters are satisfied in the anagram condition. This reduces the whole complexity of having to reiterate the map.
- [K Sized Subarray Maximum](https://www.geeksforgeeks.org/problems/maximum-of-all-subarrays-of-size-k3101/1#naive-approach-using-nested-loops-on-k-time-and-o1-space)
	- Learning: 
		- 1.) Achieved Success using a priority queue type structure using map<int , vector of int > . This allows insertion, deletion, finding in O(log(n)) complexity. Which made overall complexity O(n*log(n)).  Ideal way is to use priority queue which maintains max heap. Min heap is a special case which can also be implemented.
		-  2.) Optimal Solution is to use Deque which allows insertion and deletion at both ends of the Queue in constant (O(1)) time. The basis for the solution is that if an element is greater than elements preceding it, then it will be the greatest element in any window which comprises of it and the previous numbers. Hence in deque you elimate (pop_back) all elements while inserting in the queue which are smaller than the element encountered in the current iteration (arr[j]). While shifting the window, the only consideration is if the dq.front() == arr[i]. Now also duplicate same elements will be filled in the dequeue based when they are encountered and hence there is no problem eliminating the front in this way as if there were multiple, then even in the queue there will be multiple.
-  [Longest Harmonious Subsequence](https://leetcode.com/problems/longest-harmonious-subsequence/)
	- Learning:
		- 1.) Since it requires sub-sequence and we can skip the elements in the middle to only include select elements, sorting and re-arranging doesn't break the condition of the question. This approach also allows to use the sliding window approach.
		- 2.) An alternate is using hash-map to find if the elements with difference 1 are present and then using that approach to find the solution.
- [Contains Duplicate II](https://leetcode.com/problems/contains-duplicate-ii/)
	- Learning:
		- 1.) Original Approach was to maintain a map where the key-value pair represents element, index. Now if element doesn't exist in the map, insert it or else check if current index minus the value for index is <=k. If it its true return true or else if whole loop is traversed without it becoming true, return false. Here the complexity is O(n x log(n)) as count in cpp has complexity has time complexity of O(log(n)).
		- 2.) New Approach learnt is that, we can use unordered_set which has constant time complexity for insert, delete count etc functions. This helps bring the complexity to O(n).
- [Minimum Difference Between Highest and Lowest of K Scores](https://leetcode.com/problems/minimum-difference-between-highest-and-lowest-of-k-scores/)
	- Initial Approach : Thought that answer would be difference of consecutive elements of array. 
	- Learnings: Realised that its difference of highest and lowest of k elements chosen, this then equates to min k elements being there. Hence the answer would be the minimum among difference between highest and lowest of k window subarray in the sorted version of the array cause 
		- then there can be k-2 value between them to satisfy condition 
		- we can choose any k elements. 
		- Since its minimum, we take window size as k cause no matter how we choose k elements array, for minimum difference they would have to be k-2 paces apart in the sorted version of the array.
- [Find the K-Beauty of a Number](https://leetcode.com/problems/find-the-k-beauty-of-a-number/)
	- Initial Approach : Use log10 to find value of digit to calculate curNum and then accordingly divide by num.
	- Learning : Functions like Integer.toString(num) to convert to String. Also use of Integer.parseInt(str) to convert string to integer. Also used these function to use as string, find substring and accordingly solve the problem
- - [Sliding Window Maximum](https://leetcode.com/problems/sliding-window-maximum/)
	- Concepts : #Monotonic-Queue #SlidingWindow
	- Approach : We maintain a monotonic queue as we iterate through the array, and then we remove the elements as long as they are smaller or equal to the new value as now they can no longer be candidates to be the largest in their respective window.
	- Learnings : When using monotonic stack or queues, as each element is utmost processed once in it, the complexity for it stays O(1). And hence it doesn't make the complexity for the problem O(n^n) because the queue is getting maintained too.
	- Status : Solved




## Variable Size Window:
Here the condition isn't the window size, and the point is to maximise or minimise the window size itself, based on a given condition.
### General Format 
![[Pasted image 20250730085838.png]]
Problems-
- [Longest Substring with K Uniques](https://www.geeksforgeeks.org/problems/longest-k-unique-characters-substring0853/1)
	- Learning: The window size is alway moved to increase.Because there are 2 possibilities, if the one added element, which gets it over the limit, causes the one element to be eliminated, and then this is the same window size as before, so we can optimise by moving forward for a larger one. The other is many elements are removed to get k back to equal condition, and then we move on to increase anyway.
		- When using set, made mistake of removing element when duplicate found from set but not re-adding. Instead don't remove itself.
- [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters)
	- Concepts : #SlidingWindow #Two-Pointers 
	- Approach : We use the leftPtr to signify the start and right ptr to signify the end of the window, and then we calculate the length of the candidate as left-right+1. The set contains the values in the window, if the set contains the value we keep eliminating values from leftPtr from the set till either value isnt removed or leftPtr == rightPtr. and then we add the value of rightPtr and increase it
	- Learning: Be careful about what represents what and you are checking count of what in map! Another approach would be to compare the window size to the map size to realise about existence of duplicates! 
	- Status : Solved
- [Fruit Into Baskets](https://leetcode.com/problems/fruit-into-baskets/)
	- Concepts : #Two-Pointers #SlidingWindow 
	- Approach : We maintain a map to keep track of fruitTypes along with their lastIndex. When the set size is 2, and we encounter a new value, we remove the basket with lower lastIndex to maximise the length of possible window and add the new one in.
	- Learning: Used a different variable for count, however, we can also use j-i+1 , which is the window size to reflect the count value.
	- Staus : Solved
- [Maximum Average Subarray I](https://leetcode.com/problems/maximum-average-subarray-i/)
	- Learnings : TypeCasting slows down the code, try avoiding wherever possible to accelerate the code.
- [Max Consecutive Ones](https://leetcode.com/problems/max-consecutive-ones/)
	- Initial Approach : Used sum to calculate length, and if zero encountered, then reset sum. Maximum sum is equal to longest sub array of consecutive 1s.
	- Learning: Since it has all characteristics of sliding window, used that approach. Condition is max Length of sub-array.
- [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)
	- Approach : 
		- We maintain a int[] which functions as freq. map, and everyTime we try to see if we are exceeding the bufer, For buffer the way is to use rightPtr - leftPtr + 1 - maxFreq to see buffer. if it exceeds the limit then we elimiate from left till we are within buffer limit.
	- Learnings : 
		- Not needed Priority Queue as O(26n) is O(n). So can just use an int to maintain maxFreq. 
		- Also can make faster by maintaining array of size 26 to make retrieval faster.
		- Don't need to update maxFreq while shrinking window, as we don't need to check all valid answers in all windows, we only need max. And for a longer max the maxFreq will have to be greater to satisfy the inequality.
		- Maintaining a freqBucket helps me maintain how many values have a given freq, and that way if the current value freq decreses, it goes to the new bucket, and then we can use it. When freq decreases, we use the bucket to see how many values have to decide wether to change it or not.
		- We can use map.merge(key, 1, Integer:sum) if we want to instantiate value 1 or use integer sum to increase value	
	- Status : Solved
- [Max Consecutive Ones III](https://leetcode.com/problems/max-consecutive-ones-iii/)
	- Concepts : #Two-Pointers #SlidingWindow 
	- Approach : We use a left ptr to maintain maintain the start and rightPtr to maintain the right end of the window. When we encounter a zero if zeroCounter == k, then we try eliminating the first 0 encountered to signify the new start of the window which now has this new 0. if zero counter < k then we just increase the window to include it and same for 1. And in the increase window we calculate the length to see if its a new maximum.
	- Learning : The question is equivalent to max subarray with max k 0s.
	- Status : Solved
- [Length of Last Word](https://leetcode.com/problems/length-of-last-word/)
	- Learning : To include the case of ending string with collection of spaces, keep track of previous valid word. Also since it was substring, used sliding window concept.
- [Longest Substring With At Most K Distinct Characters](https://takeuforward.org/practice/dsa/longest-substring-with-at-most-k-distinct-characters?sidebar=0)
	- Concepts : #Two-Pointers #SlidingWindow 
	- Approach : 
		- We use a sliding window along with a map to maintain char, lastIndex. When we encounter a new value and map is at limit, we remove the value with lowest index to maximise the window size, and then we add the new value.
		- Optimal Approach : We don't need to decrease the maxFreq, because the window will increase till we have maxFreq + k < rightPtr - leftPtr, but after that it cant increase more. The only way for it to increase is when we encounter a new maxFreq which will be valid for the window, and hence the new answer will also be valid.
	- Learnings : 
		- To maintain a map which maintains value will insertion order we use 
		-  `` LinkedHashMap<Character, Integer> map = new LinkedHashMap<>(k, 0.75f, true); `` 
		- This ensures that we have access order is maintained where last access put it at the end. And because for this we need to suplly all the values to instantiate we use it, Here k is the intialSize, 0.75f is the loadFactor which triggers re sizing and true makes it order by access 
	- Status : Solved
- [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)
	- Concepts : #Strings #SlidingWindow #Two-Pointers 
	- Approach : So first we generate a map for the values in t. and the total value counter in it is t.length(). Then when we iterate over s, we maintain values for tMap when encountered. If value is there we reduce the value, but we reduce tCounter only till the value becomes = and then we dont reduce the count because these values are surplus, but we reduce the map values to keep track of how many surplus values are there during shrinking. Then when we get the tCounter == 0, we start shrinking the window to see if surplus of previous characters were encountered and do this till tCounter == 0.
	- Leanrings :
		- s.substring(start_index, endIndex exclusive)
	- Status : Solved
- [Minimum Window Subsequence](https://leetcode.com/problems/minimum-window-subsequence/)
	- Concepts : #Two-Pointers #SlidingWindow 
	- Approach : We use a rightPtr to iterate over s1 and s2Ptr to iterate over s2, whenever we match char at right and s2Ptr, we increase s2Ptr till we cover the length of s2. Now we have a valid window, so from here we start the reverse matching to see the index of starting point for result by starting revS2Ptr at s2.length()-1 and itr at rightPtr. Now this is gives us the smallest solution window in existing window. Then for restarting we find the next occurrence of s2.charAt(0), to restart from to take care of overlaps.
	- Leanrings : 
		- Initially i directly discarded the used window but you should consider that its also possible that the windows overlap.
	- Status : Solved
