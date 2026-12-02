
- [x] Two sum
	- One pass
	- build a map of [value : index] pairs as you traverse
	- see if your current value's remainder is in map or not
	- map is O(1) find, 1 map find per element for n elements
	- O(n) Time
- [x] Longest common prefix
	- for every char in first word:
		- for every word:
			- if char no match then fail
		- if fail then return output
		- otherwise add to output and continue
- [x] group anagrams
	- have a table
	- for each word:
		- sort the word
		- if the sorted word is in table, then add to the list said on the table value
		- if the sorted word is new, then add to result with itself in a list alone, save on table with value being the result index
- [x] binary search
	- use low and high ptr, init to edge
	- find middle between low and high
	- if middle is lower than target, target is higher then middle, low = mid+1
	- if middle is higher than target, target is lower than middle, high = mid-1
	- if find return if not dne
- [x] quick sort
	- use low and high ptr, init to edge
	- partition on low and high, return lt and gt, the elements between lt and gt is guaranteed to be in the correct place
	- recursively call quicksort on the spaces between low and lt-1, and between gt+1 and high
	- in partition, set lt and i to low, set gt to high
	- set a random pivot
	- until i>=gt, if current element (i) is in the lt-gt field but is not pivot, then move it to the corresponding field
		- if it is less than pivot, move to left of lt, i++
		- if it is more than pivot, move to the right of gt, i don't move
		- if it is pivot, it good, i++
	- return if low >= high
- [x] search a 2d matrix
	- convert 2d matrix to 1d array, pretend the table doesn't exist when finding middle, then converting index to 2d matrix index when comparing
- [x] valid palindrome
	- convert string using "".join(c for c in s if c.isalnum())
	- two pointers at edge, go to middle, if different, leave, exit true
- [x] reverse linked list
	- Stack push all then pop all
- [x] remove nth node form end of list
	- reverse
	- traverse normally and remove
	- reverse
- [x] LRU cache
	- Use an OrderedDict
	- move_to_end(key) moves key to the end if its in it
	- popitem(last=False) pops front
Monday
- [x] longest substring without repeating characters
	- Sliding window, keep a map of chars:bool to see if they're in the current window
	- expand window to the right if its new chars
	- shrink window from the left if its a repeated char until the repeated char is passed from the left, remember to false all the passed chars by i in map
- [x] merge intervals
	- sort the intervals by their start
		- intervals.sort(key=lambda x: x[0])
			- sort takes a key with default None, but we can specify a different key
			- key has to be a fxn, we can make a fxn with one line with lambda
			- lambda x:y takes in x and returns y, x can be many var, y is an expression returned
	- loop the intervals, if last interval's end is later or equal than this interval's begin, then merge
	- otherwise append
- [x] maximum subarray
	- DP
	- store best up to this point at that point
	- for each point, get the max between last+current vs current
	- the max overall of all the maxes is the max
Tuesday
- [x] subarray sum equals
	- keep a map of count of value to occurrence
	- loop through the elements, for each index, add to cur, and if cur-k is in count, add occurrences to total
	- add 1 to count[cur]
- [x] invert binary tree
	- Just recursively call swap on children while you are not null
- [x] binary tree level order traversal
	- recursively put nodes into a queue
	- for each level, empty the queue and put in children, add those children to a new list
Wednesday
- [x] diameter or binary tree
	- recurs through the tree
	- at each node, if its children add to more than max, set max to that
	- return to its parents 1+max(left, right), where leaves get 0
- [x] number of islands
	- loop through all
	- for each, recursively visit neighbor and set them to 0
- [x] rotting oranges
	- keep track of fresh tomatoes
	- have inital rotten in a queue
	- for every minute, pop all and visit neighbors
	- when queue is empty or no more fresh, you exit
Thursday
- [x] course schedule
	- make a table with node:neighbors that it can reach.
	- make a graph where the nodes are the courses, and the edges are the prerequisites, where a->b means b needs a.
	- run DFS on that graph, set ur state to 1, run explore on neighbors, then set ur state to 2.
	- If ur neighbor is 1, then we have issue, and we should return all and report we can't do it
	- If ur neighbor is 2, then we can skip it
	- When all's said and done and nothing's wrong, we return we can do it all and there's no loop.
- [x] course schedule ii
	- keep track of m and m2
		- m keeps track of how much dependencies each course has left
		- m2 keeps track of each course's neighbors
	- put independent courses in a queue
	- while queue is not empty, take the first one, put it in result, and find its neighbors with m2 and reduce all their m by 1, if they're 0, we can safely put them into the queue
	- if result is less than the number of courses, then we can't do it all, otherwise we can
- [x] climbing stairs
	- classic dynamic problem
	- val(n)=val(n-1)+val(n-2)
	- you can only climb 1 or 2, so in terms of all possibilities, you must account for the ones where you came from n-1, and also the ones where you came from n-2
	- with that in mind we can recursively solve very easily, but very slowly
	- to speed it up, we just keep 2 values and update them as we go from bottom to the top, starting with base cases, prev1 = 1, and prev2 = 1, and starting at 2.
Friday
- [x] coin change
	- another dynamic problem
	- val(n)=1+min(val-coin for coin in coins)
	- We're looking for minimum amount of coins, so each one adds 1 if appropriate.
	- But we are looking back more than 1 or 2, so we must store everything instead of just 2
	- bottom up again
	- in the end, if that last val(n) is too big, which we initialized it to be big, we'll know there's no such sequence, but otherwise that's the answer
- [x] product of array except self
	- two two passes, only 1 array is needed, but u can do 2 to comprehend
	- l[i] keeps track of everything before i multiplied tgt
	- r[i] keeps track of everything after i multiplied tgt
	- at the edges, it's just 1
	- then just mult tgt two lists for each index
	- for 1 list, you can just loop once, and for the second loop, keep a single var and update list element with it, then update it with list element
- [x] subsets
	- lets say the function is f(i,l) with a new i=0 and empty l
	- i scans the nums, l keeps track of the current sublist
	- we call return f(i+1,l)+f(i+1,l+nums[i])
	- we double each time, and this will cover all grounds, 2^n
	- if i is up, return the list we have made l as a sublist so the total can add it all tgt into a big list


Data structures

- [x] 20 Valid Parentheses
	  - Use a stack, when seeing beginning, append, when seeing ending, you check if stack is empty or top is not the corresponding pair, if that's so, then return False
	  - the pair list just has the ending : beginning
	  - if everything computes with empty stack at the end then return True, else false
- [ ] 739 Daily Temperatures
  - 
- [ ] 215 Kth Largest Element in an Array
  - 
- [ ] 347 Top K Frequent Elements
  - 
- [ ] 23 Merge k Sorted Lists
  - 
- [ ] 295 Find Median from Data Stream
  - 
- [ ] 208 Implement Trie
  - 
- [ ] 212 Word Search II
  - 
- [ ] 547 Number of Provinces
  - 
- [ ] 684 Redundant Connection
  - 

Linked lists and pointers

- [ ] 141 Linked List Cycle
  - 
- [ ] 876 Middle of the Linked List
  - 
- [ ] 21 Merge Two Sorted Lists
  - 
- [ ] 206 Reverse Linked List (O(1) space)
  - 
- [ ] 19 Remove Nth Node From End of List (two pointers)
  - 

Binary search and greedy

- [ ] 33 Search in Rotated Sorted Array
  - 
- [ ] 875 Koko Eating Bananas
  - 
- [ ] 55 Jump Game
  - 
- [ ] 435 Non-overlapping Intervals
  - 

Trees and graphs

- [ ] 98 Validate Binary Search Tree
  - 
- [ ] 235 Lowest Common Ancestor of a BST
  - 
- [ ] 230 Kth Smallest Element in a BST
  - 
- [ ] 743 Network Delay Time
  - 

Dynamic programming

- [ ] 198 House Robber
  - 
- [ ] 62 Unique Paths
  - 
- [ ] 1143 Longest Common Subsequence
  - 
- [ ] 72 Edit Distance
  - 
- [ ] 416 Partition Equal Subset Sum
  - 
- [ ] 300 Longest Increasing Subsequence
  - 

Backtracking

- [ ] 46 Permutations
  - 
- [ ] 39 Combination Sum
  - 
- [ ] 79 Word Search
  - 

Other

- [ ] 136 Single Number
  - 
- [ ] 912 Sort an Array (merge sort)
  - 
- [ ] 175 Combine Two Tables (SQL)
  - 
- [ ] 183 Customers Who Never Order (SQL)
  - 
- [ ] 184 Department Highest Salary (SQL)
  -