---
description: This page deals with Basic Python Questions
---

# Basics

There are some common programming techniques that you must be familiar with if you want to be comfortable enough to solve Python questions live during an interview. Here we have summarized a few of such techniques but do hone your skills using platforms like Leet code to ensure that you perform well during interviews.

We have collated some resources from the internet as a starting point to help you prepare on this:

* [14 Coding Interview Patterns](https://hackernoon.com/14-patterns-to-ace-any-coding-interview-question-c5bb3357f6ed)
* [Sliding Window patterns](https://leetcode.com/problems/frequency-of-the-most-frequent-element/solutions/1175088/C++-Maximum-Sliding-Window-Cheatsheet-Template/)
* [Two Pointers Patterns](https://leetcode.com/discuss/study-guide/1688903/Solved-all-two-pointers-problems-in-100-days)
* [Substring Problem Patterns](https://leetcode.com/problems/minimum-window-substring/solutions/26808/Here-is-a-10-line-template-that-can-solve-most-'substring'-problems/)
* [Dynamic Programming Patterns](https://leetcode.com/discuss/study-guide/458695/Dynamic-Programming-Patterns)
* [Binary Search Patterns](https://leetcode.com/discuss/study-guide/786126/Python-Powerful-Ultimate-Binary-Search-Template.-Solved-many-problems)
* [Backtracking Patterns](https://leetcode.com/problems/permutations/solutions/18239/A-general-approach-to-backtracking-questions-in-Java-\(Subsets-Permutations-Combination-Sum-Palindrome-Partioning\)/)
* [Tree Patterns](https://leetcode.com/discuss/study-guide/937307/Iterative-or-Recursive-or-DFS-and-BFS-Tree-Traversal-or-In-Pre-Post-and-LevelOrder-or-Views)
  * [Tree Iterative Traversal](https://medium.com/leetcode-patterns/leetcode-pattern-0-iterative-traversals-on-trees-d373568eb0ec)
  * [Tree Question Pattern](https://leetcode.com/discuss/study-guide/2879240/TREE-QUESTION-PATTERN-2023-oror-TREE-STUDY-GUIDE)
* [Graph Patterns](https://leetcode.com/discuss/study-guide/655708/Graph-For-Beginners-Problems-or-Pattern-or-Sample-Solutions)
* [Monotonic Stack Patterns](https://leetcode.com/discuss/study-guide/2347639/A-comprehensive-guide-and-template-for-monotonic-stack-based-problems)
* [Bit Manipulation Patterns](https://leetcode.com/discuss/study-guide/3901862/All-Types-of-Patterns-for-Bits-Manipulations-and-How-to-use-it)
* [String Question Patterns](https://leetcode.com/discuss/study-guide/2001789/Collections-of-Important-String-questions-Pattern)
* [DFS + BFS Patterns (1)](https://medium.com/leetcode-patterns/leetcode-pattern-2-dfs-bfs-25-of-the-problems-part-2-a5b269597f52)
* [DFS + BFS Patterns (2)](https://medium.com/leetcode-patterns/leetcode-pattern-2-dfs-bfs-25-of-the-problems-part-2-a5b269597f52)

### Questions

<details>

<summary>[SNAPCHAT] Palindrome Checker</summary>

Given a string, determine whether any permutation of it is a palindrome.

For example, _carerac_ should return _true_, since it can be rearranged to form _racecar_, which is a palindrome. _sunset_ should return _false_, since there’s no rearrangement that can form a palindrome.

**Answer**

<pre class="language-python"><code class="lang-python"># A string can be a palindrome only if it has even pair of characters and at max 1 odd character
<strong>def palindrome(x):
</strong>    char_dict = {}
    for i in x:
# we will check if the element exists else we will add it to the dictionary
        try:
            char_dict[i] = char_dict[i] + 1
        except:
            char_dict.update({i:1})
 # next we will create a list of element counts and use list comprehension 
 # to check if odd element count is 1 and rest all even           
    check = list(char_dict.values())
    if (len([temp for temp in check if temp%2==1]) == 1 and len([temp for temp in check if temp%2==0]) > 1):
        return "palindrome"
    else:
        return "not palindrome"
    
print(palindrome("carerac"))
print(palindrome("abc"))
</code></pre>

</details>

<details>

<summary>Pattern Generation</summary>

Write a function to generate this pattern:\
1\
2 3\
4 5 6

Now change the code to output\
1\
1 2\
1 2 3

**Answer**

```python
def pyramid(n):
    counter = 1
    max = 1
    while(max<n):
        for i in range(max, max+counter): # for the second pattern change max to 1
            print(i, end=" ")
            max=max+1
        counter=counter+1
        print(" ")
    
pyramid(6)
```

</details>

<details>

<summary>[UBER] <a href="https://leetcode.com/problems/combination-sum/description/">Sum to N</a></summary>

Given a list of positive integers, find all combinations that equal the value N.

Example:

_integers = \[2,3,5], target = 8,_

_output = \[\[2,2,2,2],\[2,3,3],\[3,5]]_

**Answer**

We will solve it in 2 ways, one using itertools the other one using recursion:

```python
def combinationSum(candidates, target):
    ans = []                                        # for adding all the answers
    def traverse(candid, arr, sm):                  # arr : an array that contains the accused combination; sm : is the sum of all elements of arr 
        if sm == target: ans.append(arr)            # If sum is equal to target then add it to the final list
        if sm >= target: return                     # If sum is greater than target then no need to move further.
        for i in range(len(candid)):                # we will traverse each element from the array.
            traverse(candid[i:], arr + [candid[i]], sm+candid[i])   #most important, splice the array including the current index, splicing in order to handle the duplicates.
    traverse(candidates,[], 0)
    return ans

combinationSum([2, 3, 5], 8)
```

```python
import itertools
integers = [2,3,5]
target = 8
final = []
# output = [[2,2,2,2],[2,3,3],[3,5]]

max = target//min(integers)
for i in range(1,max+1):
  a = list(itertools.combinations_with_replacement(integers,i))
  for k in a:
    
    if sum(list(k)) == target:
      final.append(k)

print(final)
```

</details>

<details>

<summary>[STARBUCKS] Max Profit</summary>

Given a list of stock prices in ascending order by datetime, write a function that outputs the max profit by buying and selling at a specific interval.

_Example:_

_stock\_prices = \[10,5,20,32,25,12]_

_buy –> 5 sell –> 32_

**Answer**

```python
li = [10,5,20,32,25,12]
diff = 0
for i,j in enumerate(li):
    try:
        if(diff<(max(li[i+1:])-j)):
            diff = max(li[i+1:])-j
            buy = j
            sell = max(li[i+1:])
        print(j, max(li[i+1:]))
    except:
        print("end")
    
print(buy, sell, diff)
```

</details>

<details>

<summary>[IBM] Isomorphic string check</summary>

Write a function which will check if each character of string1 can be mapped to a unique character of string2.

_Example: string1 = ‘donut’ string2 = ‘fatty’_

_string\_map(string1, string2) == False # as n and u both get mapped to t_

_string1 = ‘enemy’ string2 = ‘enemy’_

_string\_map(string1, string2) == True # as e’s get mapped to e even though there is two e_

_string1 = ‘enemy’ string2 = ‘yneme’_

_string\_map(string1, string2) == False # as e’s dont get mapped uniquely_

**Answer**

```python
def string_map(string1, string2):    
    if(string1==string2):
        status = True
    elif(len(string1)!=len(string2)):
        status = False
    else:
        tempstore = {}
        for i,j in enumerate(string1):
            if(j in tempstore):               
                if(tempstore[j] != string2[i]):
                    status = False
                    break
            elif(string2[i] in tempstore.values()):
                    status = False
                    break
            else:
                tempstore[j] = string2[i]
                status = True
    return status

print(string_map('enemy', 'enemy'))
print(string_map('enemy', 'yneme'))
print(string_map('cat', 'ftt'))
print(string_map('ctt', 'fat'))
print(string_map('cat', 'fat'))
```

</details>

<details>

<summary>[WORKDAY] Sorted String merge</summary>

Given two sorted lists, write a function to merge them into one sorted list.

What’s the time complexity?

**Answer**

{% code overflow="wrap" %}
```python
def mergeArrays(arr1, arr2):
    
    n1 = len(arr1)
    n2 = len(arr2)
    arr3 = [None] * (n1 + n2)
    i = 0
    j = 0
    k = 0
    # Traverse both array
    while i < n1 and j < n2:     
        # Check if current element of first array is smaller than current element of second array. 
        # If yes, store first array element and increment first array index. Otherwise do same with second array
        
        if arr1[i] < arr2[j]:
            arr3[k] = arr1[i]
            k = k + 1
            i = i + 1
        else:
            arr3[k] = arr2[j]
            k = k + 1
            j = j + 1
     
    # Store remaining elements
    # of first array
    while i < n1:
        arr3[k] = arr1[i];
        k = k + 1
        i = i + 1
 
    # Store remaining elements
    # of second array
    while j < n2:
        arr3[k] = arr2[j];
        k = k + 1
        j = j + 1
    print("Array after merging")
    for i in range(n1 + n2):
        print(str(arr3[i]), end = " ")
 

arr1 = [1, 3, 5, 7]
arr2 = [2, 4, 6, 8]
mergeArrays(arr1, arr2)

# Next coming to the time complexity it is linear as the execution time of the algorithm grows in direct proportion to the size of the data set it is processing.
# For merging two arrays, we are always going to iterate through both of them no matter what, 
# so the number of iterations will always be m+n and the time complexity being O(m+n) where m = len(arr1) and n = len(arr2)
```
{% endcode %}

</details>

<details>

<summary>[POSTMATES] Weekly Aggregation</summary>

Given a list of timestamps in sequential order, return a list of lists grouped by week (7 days) using the first timestamp as the starting point.

_Example:_

_ts = \[ ‘2019-01-01’, ‘2019-01-02’, ‘2019-01-08’, ‘2019-02-01’, ‘2019-02-02’, ‘2019-02-05’, ]_

_output = \[ \[‘2019-01-01’, ‘2019-01-02’], \[‘2019-01-08’], \[‘2019-02-01’, ‘2019-02-02’], \[‘2019-02-05’] ]_

**Answer**

{% code overflow="wrap" %}
```python
ts = [
    '2019-01-01', 
    '2019-01-02',
    '2019-01-08', 
    '2019-02-01', 
    '2019-02-02',
    '2019-02-05',
]

from datetime import datetime as dt
from itertools import groupby

first = dt.strptime(inp[0], "%Y-%m-%d")
out = []

for k, g in groupby(ts, key=lambda d: (dt.strptime(d, "%Y-%m-%d") - first).days // 7 ):
    out.append(list(g))

print(out)
```
{% endcode %}

</details>

<details>

<summary>[MICROSOFT] Find the missing number</summary>

You have an array of integers of length n spanning 0 to n with one missing. Write a function that returns the missing number in the array

_Example:_

_nums = \[0,1,2,4,5] missingNumber(nums) -> 3_

Complexity of O(N) required.

**Answer**

```python
def missingNumber(nums):

  diff = 0
  miss_num = []
  for i, j in enumerate(nums):
    try:
      t_diff = nums[i+1]-nums[i]
      if t_diff>0:
        for k in range(i+1,i+t_diff):
          # print(k)
          miss_num.append(k)
    except:
      pass
  return miss_num

nums = [0,1,2,5,6]
missingNumber(nums)
```

</details>

<details>

<summary>[SQUARE] Book Combinations</summary>

You have store credit of N dollars. However, you don’t want to walk a long distance with heavy books, but you want to spend all of your store credit.

Let’s say we have a list of books in the format of tuples where the first value is the price and the second value is the weight of the book -> (price,weight).

Write a function _optimal\_books_ to retrieve the combination allows you to spend all of your store credit while getting at least two books at the lowest weight.

_Note: you should spend all your credit and getting at least 2 books, If no such condition satisfied just return empty list._

_Example:_

```
N = 18
books = [(17,8), (9,4), (18,5), (11,9), (1,2), (13,7), (7,5), (3,6), (10,8)]

def optimal_books(N, books) -> [(17,8),(1,2)]
```

**Answer**

{% code overflow="wrap" %}
```python
# Let's take this step by step
import itertools

def optimal_books(N, books):
    print("(Price,Weight) details of books: ",books)
    print("Store Credit: ",N)
    final_books = [] # empty list to store the final books
    # sorting the books by weight as we need the lightest books
    sorted_books = sorted(books, key = lambda x:x[1]) 
    price = [i[0] for i in sorted_books] #list of prices sorted by weight
    
    for i in range(2,len(price)+1):
        templist = (list(itertools.combinations(price,i))) # generating all combinations of price
        res = [sum(j) for j in templist] # summing individual combination to get total price of each combination
        if N in res: # if the result matches traceback traceback and append the combination         
            tempbooks = (templist[res.index(N)])            
            for k in tempbooks:
                final_books.append(sorted_books[price.index(k)])            
            break
            
    return final_books
        
N = 18
books = [(17,8), (9,4), (18,5), (11,9), (1,2), (13,7), (7,5), (3,6), (10,8)]
print("Best Combination: ",optimal_books(N,books))
```
{% endcode %}

</details>

<details>

<summary>[WISH] Intersecting Lines</summary>

Say you are given a list of tuples where the first element is the slope of a line and the second element is the y-intercept of a line.

Write a function find\_intersecting to find which lines, if any, intersect with any of the others in the given x\_range.

_Example_

`tuple_list = [(2, 3), (-3, 5), (4, 6), (5, 7)] x_range = (0, 1)`

_Output_

`def find_intersecting(tuple_list, x_range) -> [(2,3), (-3,5)]`

**Answer**

```python
# for 2 lines to intersect the formulas used here are:
# y = mx + c
# x = (c2-c1)/(m1-m2)
# https://www.cuemath.com/geometry/intersection-of-two-lines/ Check this link for details of the formula

def intersectinglines(tuple_list,x_range):
    output=[]
    for i in range(len(tuple_list)):
        for j in range(i+1,len(tuple_list)):

            x = (tuple_list[j][1]-tuple_list[i][1])/(tuple_list[i][0]-tuple_list[j][0])
            y = tuple_list[j][1]*x+tuple_list[j][0]

            if x>=x_range[0] and x<=x_range[1]:
                output.extend([tuple_list[i],tuple_list[j]])
    return output

tuple_list = [(2, 3), (-3, 5), (4, 6), (5, 7)]
x_range = (0, 1)

intersectinglines(tuple_list, x_range)
```

</details>

<details>

<summary>Find the majority element in a list.</summary>

a = \[2,3,4,6, 6, 2,2] answer --> 2

**Answer**

```python
a = [2,3,4,6, 6, 2,2]

def major_ele(x):
    counter_dict = {}
    for i in a:
        if i not in counter_dict:
           counter_dict.update({i:1})
        else:
           counter_dict[i] =  counter_dict[i] + 1 
    for i,j in counter_dict.items():
        if j == max(list(counter_dict.values())):
            return i

print(major_ele(a))
```

</details>

<details>

<summary>[INTUIT] Iterator</summary>

Implement an iterator function which takes three iterators as the input and sorts them.

**Answer**

2 Solutions are provided below:

```python
import heapq

def sorted_merge(*iterators):
    # Use heapq.merge to merge and sort the input iterators
    sorted_iterator = heapq.merge(*iterators)
    
    # Return the sorted iterator
    return sorted_iterator

# Example usage:
if __name__ == "__main__":
    # Create three sorted iterators (lists in this case)
    iterator1 = iter([1, 3, 5, 7])
    iterator2 = iter([2, 4, 6, 8])
    iterator3 = iter([0, 9, 10])
    
    # Merge and sort the iterators
    sorted_iterator = sorted_merge(iterator1, iterator2, iterator3)
    
    # Iterate through the sorted values
    for value in sorted_iterator:
        print(value)

```

```python
def sort_iterators(it1, it2, it3):
  """Sorts three iterators.

  Args:
    it1: The first iterator.
    it2: The second iterator.
    it3: The third iterator.

  Returns:
    An iterator that yields the sorted elements of the three iterators.
  """
  # Create a list to store the elements of the three iterators.
  elements = []

  # Iterate over the three iterators and add the elements to the list.
  for element in it1:
    elements.append(element)
  for element in it2:
    elements.append(element)
  for element in it3:
    elements.append(element)

  # Sort the list.
  elements.sort()

  # Create an iterator that yields the elements of the sorted list.
  return iter(elements)
```

</details>

<details>

<summary>[SPLUNK] Last Page Number</summary>

We're given a string of integers that represent page numbers.

Write a function to return the last page number in the string. If the string of integers is not in correct page order, return the last number in order.

```
input = '12345'
output = 5

input = '12345678910111213'
output = 13

input = '1235678'
output = 3
```

**Answer**

```python
def get_last_page(int_string):
    print(int_string)
    count = 0
    counter2 = 0
    for i in int_string:
        count = count+1+counter2//10
        counter2 = counter2+1
        if(str(counter2)==int_string[count-1:count+counter2//10]):
            pass
        else:
            return counter2-1
```

</details>

<details>

<summary>Python Recursion</summary>

Explain Python recursion with an example.

**Answer**

Recursion is a programming technique that allows a function to call itself. This can be useful for solving problems that involve self-similar structures, such as trees and graphs.

```python
def factorial(n): # 6! = 6*3*2*1
  if(n==0 or n==1): # define the base case
    return 1
  return factorial(n-1)*n # recursively call the func

factorial(6)
```

This function works by calling itself recursively to calculate the factorial. The base cases are when n is 0 or 1, in which case the function simply returns n.

Recursion can be a powerful tool, but it is important to use it carefully. If a recursive function is not designed carefully, it can easily lead to stack overflows.

</details>

<details>

<summary>[INTUIT] <a href="https://leetcode.com/problems/subarray-product-less-than-k/">Subarray Product Less Than K</a></summary>

This was asked in INTUIT Sr. Data Scientist initial round using Glider

Given an array of integers `nums` and an integer `k`, return _the number of contiguous subarrays where the product of all the elements in the subarray is strictly less than_ `k`.

**Example 1:**

<pre><code><strong>Input: nums = [10,5,2,6], k = 100
</strong><strong>Output: 8
</strong><strong>Explanation: The 8 subarrays that have product less than 100 are:
</strong>[10], [5], [2], [6], [10, 5], [5, 2], [2, 6], [5, 2, 6]
Note that [10, 5, 2] is not included as the product of 100 is not strictly less than k.
</code></pre>

**Example 2:**

<pre><code><strong>Input: nums = [1,2,3], k = 0
</strong><strong>Output: 0
</strong></code></pre>

**Constraints:**

* `1 <= nums.length <= 3 * 104`
* `1 <= nums[i] <= 1000`
* `0 <= k <= 106`

**Answer**

You are not only required to solve the problem in a limited time frame (\~30mins) but the ask is also to ensure that the all test-cases pass and at least one of them fails if the code does not meet the required time complexity even if you get the required answer.

```python
class Solution:
    def numSubarrayProductLessThanK(self, nums: List[int], max_product: int) -> int:        
        result = 0
        for i in range(1, len(nums)):
            for j, l in enumerate(nums):
                temp = nums[j:j+i]
                res = 1
                for m in temp:
                    res = m*res
                if(res<max_product and len(temp)==i):
                    result +=1      
        return result
```

The above code fails some test cases as it has O(n^3) complexity. There is the two-pointer or inchworm approach given below which solves the problem along with taking care of the complexity. Click on the Leetcode link above and check the discussions if you want to understand it better:

```python
class Solution:
    def numSubarrayProductLessThanK(self, nums: List[int], max_product: int) -> int:        
        left = 0
        result = 0
        product = 1
        
        for right in range(len(nums)):
            product *= nums[right]
            
            if product >= max_product:
                while product >= max_product and left <= right:
                    product /= nums[left]
                    left += 1
            
            result += right - left + 1
        
        return result
```

</details>

<details>

<summary><a href="https://leetcode.com/problems/reverse-vowels-of-a-string/description/?envType=study-plan-v2&#x26;envId=leetcode-75">Reverse Vowels in a String</a></summary>

Given a string `s`, reverse only all the vowels in the string and return it.

The vowels are `'a'`, `'e'`, `'i'`, `'o'`, and `'u'`, and they can appear in both lower and upper cases, more than once.

**Example 1:**

<pre><code><strong>Input: s = "hello"
</strong><strong>Output: "holle"
</strong></code></pre>

**Example 2:**

<pre><code><strong>Input: s = "leetcode"
</strong><strong>Output: "leotcede"
</strong></code></pre>

**Answer**

This can be solved using the 2-pointer approach:

```python
class Solution:
    def reverseVowels(self, s: str) -> str:
        s = list(s)
        vow = "aeiouAEIOU"
        left = 0
        right = len(s)-1
        while left < right:
            if s[left] in vow and s[right] in vow:
                
                s[left], s[right] = s[right], s[left]
                
                left += 1; right -= 1
            
            elif s[left] not in vow:
                left += 1
            
            elif s[right] not in vow:
                right -= 1            
        return ''.join(s)
```

</details>

<details>

<summary><a href="https://leetcode.com/problems/move-zeroes/description/?envType=study-plan-v2&#x26;envId=leetcode-75">Swap numbers</a></summary>

Given an integer array `nums`, move all `0`'s to the end of it while maintaining the relative order of the non-zero elements.

**Note** that you must do this in-place without making a copy of the array.

**Example:**

<pre><code><strong>Input: nums = [0,1,0,3,12]
</strong><strong>Output: [1,3,12,0,0]
</strong></code></pre>

**Answer**

```python
class Solution:
    def moveZeroes(self, nums: list) -> None:
        slow = 0
        for fast in range(len(nums)):
            if nums[fast] != 0 and nums[slow] == 0:
                nums[slow], nums[fast] = nums[fast], nums[slow]

            # wait while we find a non-zero element to
            # swap with you
            if nums[slow] != 0:
                slow += 1
```

**Algorithm complexity:**\
_&#x54;ime complexity: O(n)_. Our fast pointer does not visit the same spot twice.\
_&#x53;pace complexity: O(1)_. All operations are made in-place

</details>

<details>

<summary>[SALESFORCE] Interpolation</summary>

![to check if odd element count is 1 and rest all even diagram in Basics](../.gitbook/assets/image.png)

**Answer**

```python
x = [25, 50, 100]
y = [5.0, 4.0, 3.0]

def interporlate(n):
  if(n in x):
    return y[x.index(n)]
  elif(n > x[-1]):
    x_t = x[-1]-x[-2]
    y_t = y[-1]-y[-2]
    return y[-1] + (y_t / x_t * (n-x[-1]))
  elif(n < x[0]):
    x_t = x[0]-x[1]
    y_t = y[0]-y[1]
    return y[0] + (y_t / x_t * (n-x[0]))
  else:
    for i,j in enumerate(x):
      if n<j:
        break
    x_t = x[i-1]-x[i]
    y_t = y[i-1]-y[i]
    return y[i-1] + (y_t / x_t * (n-x[i-1]))


print(interporlate(50))
print(interporlate(150))
print(interporlate(25))
print(interporlate(75))
```

</details>

<details>

<summary>[SALESFORCE] Prison Problem</summary>

<img src="../.gitbook/assets/image (1).png" alt="to check if odd element count is 1 and rest all even diagram in Basics" data-size="original">

**Answer**

```python
def prison(size, x, y):
  x_t = list(range(0,6,1))
  y_t = list(range(0,6,1))
  x_t = [a for a in x_t if a not in x]
  y_t = [a for a in y_t if a not in y]

  # accounting for the outer walls, we will add 0 as starting
  # and add +1 to all others
  x_t = list(map(lambda t: t + 1, x_t))
  y_t = list(map(lambda t: t + 1, y_t))
  x_t.insert(0,0)
  y_t.insert(0,0)

  max_x = 1
  max_y = 1

  for i,j in enumerate(x_t):
    try:
      if(max_x< x_t[i+1]-j):
        max_x = x_t[i+1] -j    
    except:
      pass

  for i,j in enumerate(y_t):
    try:
      if(max_y< y_t[i+1]-j):
        max_y = y_t[i+1] -j
    except:
      pass

  return "Max cell size: ", max_x*max_y


prison(5, [3, 2], [0, 1, 3])
```

</details>

<details>

<summary>[PINTEREST] Mirror Binary Tree</summary>

Given the root of a binary tree, determine whether the tree is symmetric—that is, whether it forms a mirror image of itself around its center. Two subtrees mirror each other when their root values match, the left child of one mirrors the right child of the other, and the right child of one mirrors the left child of the other.

**Answer**

We can compare the left and right subtrees recursively using a helper `is_mirror(left, right)`:

* If both nodes are `None`, they mirror each other (`True`).
* If only one node is `None`, the structure differs (`False`).
* Otherwise, verify that `left.val == right.val`, `left.left` mirrors `right.right`, and `left.right` mirrors `right.left`.

**Step-by-step trace:** Consider the symmetric tree `[1, 2, 2, 3, 4, 4, 3]`:

1. Start at root `1` and call `is_mirror(root.left=2, root.right=2)`. Both values equal `2`.
2. Check outer pair `is_mirror(left.left=3, right.right=3)`: values match, and their `None` children return `True`.
3. Check inner pair `is_mirror(left.right=4, right.left=4)`: values match, and their `None` children return `True`.
4. All checks return `True`, so the tree is symmetric. By contrast, for `[1, 2, 2, None, 3, None, 3]`, the outer check compares `left.left=None` with `right.right=3` and immediately returns `False`.

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val = val
        self.left = left
        self.right = right


def is_symmetric(root: TreeNode | None) -> bool:
    """Return True if the binary tree is a mirror image of itself."""
    def is_mirror(left: TreeNode | None, right: TreeNode | None) -> bool:
        if left is None and right is None:
            return True
        if left is None or right is None:
            return False
        return (
            left.val == right.val
            and is_mirror(left.left, right.right)
            and is_mirror(left.right, right.left)
        )

    return True if root is None else is_mirror(root.left, root.right)


# Example usage
sym_tree = TreeNode(
    1,
    TreeNode(2, TreeNode(3), TreeNode(4)),
    TreeNode(2, TreeNode(4), TreeNode(3)),
)
print(is_symmetric(sym_tree))  # True
```

* **Time Complexity:** $$O(N)$$, since each of the $$N$$ nodes is visited at most once.
* **Space Complexity:** $$O(H)$$ for the recursion call stack, where $$H$$ is the height of the tree ($$O(\log N)$$ for a balanced tree and $$O(N)$$ in the worst case of a skewed tree).

</details>

<details>

<summary>[FACEBOOK] Friendship Distance</summary>

You are given an undirected social network represented by a list of friendship edges between users. Write a function that finds the shortest connection distance between two given users `start` and `target`.

Note on distance definition: along the shortest path `A - B - D - E` for edges `(A, B), (A, C), (B, D), (D, E)`, there are **3 friendship edges (hops)** separating `A` and `E`, which corresponds to **2 intermediate friends** (`B` and `D`) between them (direct friends have `1` edge and `0` intermediate friends). Below we return the number of **intermediate friends** (returning `0` if `start == target` and `-1` if the users are disconnected).

**Answer**

Because all friendship edges are unweighted, **Breadth-First Search (BFS)** guarantees finding the shortest path on the first visit to `target`:

1. Build an undirected adjacency list from the edge list.
2. Run BFS starting from `start`, tracking `(user, edges_traversed)` in a queue and marking visited users immediately upon enqueuing.
3. The first time `target` is reached as a neighbor of `user`, the total edge count (hops) is `edges_traversed + 1`, so the number of intermediate friends is `(edges_traversed + 1) - 1 = edges_traversed`.

```python
from collections import defaultdict, deque


def min_intermediate_friends(edges: list[tuple[str, str]], start: str, target: str) -> int:
    """Return the minimum number of intermediate friends between start and target.

    For example, path A - B - D - E has 3 edges (hops) and 2 intermediate friends (B, D).
    Returns 0 if start == target (or direct friends), and -1 if unreachable.
    """
    if start == target:
        return 0

    adj = defaultdict(list)
    for u, v in edges:
        adj[u].append(v)
        adj[v].append(u)

    visited = {start}
    queue = deque([(start, 0)])  # (current_user, edges_from_start)

    while queue:
        user, hops = queue.popleft()
        for neighbor in adj[user]:
            if neighbor == target:
                # Total hops is hops + 1; intermediate friends = (hops + 1) - 1 = hops
                return hops
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append((neighbor, hops + 1))

    return -1


# Example usage
edges = [("A", "B"), ("A", "C"), ("B", "D"), ("D", "E")]
print(min_intermediate_friends(edges, "A", "E"))  # 2 (intermediate: B, D; 3 total edges)
```

* **Time Complexity:** $$O(V + E)$$, where $$V$$ is the number of users and $$E$$ is the number of friendship edges.
* **Space Complexity:** $$O(V + E)$$ to store the adjacency list, visited set, and BFS queue.

</details>

<details>

<summary>[PALANTIR] Perfect Square Count</summary>

Given a positive integer $$n$$, compute the minimum number of perfect square numbers (such as $$1, 4, 9, 16, \dots$$) whose sum equals $$n$$.

For instance:

* Input: `n = 7` -> Output: `4` (since $$7 = 4 + 1 + 1 + 1$$)
* Input: `n = 13` -> Output: `2` (since $$13 = 4 + 9$$)

**Answer**

This is an unbounded coin-change style optimization problem solvable via bottom-up **Dynamic Programming**. Let `dp[i]` hold the fewest perfect squares needed to sum to `i`:

* **Step 1 (Base case):** `dp[0] = 0` (zero squares needed to make `0`).
* **Step 2 (Recurrence):** To build `i`, the last square added must be some $$s = k^2 \le i$$, leaving `i - s` to be solved optimally in `dp[i - s]` squares:

$$\text{dp}[i] = \min_{s = k^2 \le i} \big(\text{dp}[i - s] + 1\big)$$

* **Step 3 (Worked trace for `n = 7`):** Available squares $$\le 7$$ are `{1, 4}`:
  * `dp[0] = 0`
  * `dp[1] = dp[1 - 1] + 1 = 1` (`1`)
  * `dp[2] = dp[2 - 1] + 1 = 2` (`1 + 1`)
  * `dp[3] = dp[3 - 1] + 1 = 3` (`1 + 1 + 1`)
  * `dp[4] = min(dp[3] + 1, dp[4 - 4] + 1) = min(4, 1) = 1` (`4`)
  * `dp[5] = min(dp[4] + 1, dp[5 - 4] + 1) = 2` (`4 + 1`)
  * `dp[6] = min(dp[5] + 1, dp[6 - 4] + 1) = 3` (`4 + 1 + 1`)
  * `dp[7] = min(dp[6] + 1, dp[7 - 4] + 1) = min(4, 4) = 4` (`4 + 1 + 1 + 1`)

```python
import math


def min_perfect_squares(n: int) -> int:
    """Return the minimum count of perfect squares that sum to n."""
    if n <= 0:
        return 0

    dp = [float("inf")] * (n + 1)
    dp[0] = 0
    squares = [k * k for k in range(1, math.isqrt(n) + 1)]

    for i in range(1, n + 1):
        for sq in squares:
            if sq > i:
                break
            dp[i] = min(dp[i], dp[i - sq] + 1)

    return dp[n]


# Example usage
print(min_perfect_squares(7))   # 4
print(min_perfect_squares(13))  # 2
```

* **Time Complexity:** $$O(n \sqrt{n})$$, because for each value up to $$n$$ we check at most $$\lfloor \sqrt{n} \rfloor$$ squares.
* **Space Complexity:** $$O(n)$$ for the `dp` array.

</details>

<details>

<summary>[UBER] Max Sum Increasing Subsequence</summary>

Given a list of positive integers, find the largest sum achievable by a strictly increasing subsequence (elements must preserve relative order, though they do not need to be contiguous).

For example:

* Input: `[5, 4, 3, 2, 1]` -> Output: `5` (no multi-element strictly increasing subsequence exists, so the maximum single element is chosen)
* Input: `[3, 2, 5, 7, 6]` -> Output: `15` (from `3 + 5 + 7`)

**Answer**

We adapt the classic Longest Increasing Subsequence DP. Define `dp[i]` as the maximum sum of any strictly increasing subsequence ending at index `i`:

* **Step 1 (Initialize):** `dp = nums[:]` (every element on its own is a valid length-1 subsequence).
* **Step 2 (Transition):** For each `i` and each earlier index `j < i`, if `nums[j] < nums[i]`, we can extend the best subsequence ending at `j` with `nums[i]`:

$$\text{dp}[i] = \max\Big(\text{dp}[i],\; \max_{j < i,\; \text{nums}[j] < \text{nums}[i]} (\text{dp}[j] + \text{nums}[i])\Big)$$

* **Step 3 (Worked trace for `[3, 2, 5, 7, 6]`):**
  * Start: `dp = [3, 2, 5, 7, 6]`
  * `i = 1 (val 2)`: no `j < 1` has `nums[j] < 2` → `dp[1] = 2`
  * `i = 2 (val 5)`: `3 < 5` (`3+5=8`) and `2 < 5` (`2+5=7`) → `dp[2] = 8`
  * `i = 3 (val 7)`: extends `5` (`8+7=15`) → `dp[3] = 15`
  * `i = 4 (val 6)`: extends `5` (`8+6=14`) → `dp[4] = 14`
  * Answer = `max([3, 2, 8, 15, 14]) = 15`.

```python
def max_sum_increasing_subsequence(nums: list[int]) -> int:
    """Return the maximum sum of a strictly increasing subsequence in nums."""
    if not nums:
        return 0

    dp = nums[:]
    for i in range(1, len(nums)):
        for j in range(i):
            if nums[j] < nums[i]:
                dp[i] = max(dp[i], dp[j] + nums[i])

    return max(dp)


# Example usage
print(max_sum_increasing_subsequence([5, 4, 3, 2, 1]))  # 5
print(max_sum_increasing_subsequence([3, 2, 5, 7, 6]))  # 15
```

* **Time Complexity:** $$O(n^2)$$, due to the nested loop over pairs `(j, i)`.
* **Space Complexity:** $$O(n)$$ for the `dp` array.

</details>

<details>

<summary>[STRIPE] Integer Partitions</summary>

Given a positive integer $$n$$, generate all unique integer partitions of $$n$$—all combinations of positive integers that sum to $$n$$ where ordering does not matter (for example, `[1, 3]` and `[3, 1]` are considered the same partition).

For `n = 4`, the function should produce: `[1, 1, 1, 1]`, `[1, 1, 2]`, `[1, 3]`, `[2, 2]`, and `[4]`.

**Answer**

To avoid generating duplicate permutations of the same partition (like `[1, 3]` and `[3, 1]`), we use **backtracking** and constrain each chosen summand `v` to satisfy `v >= min_val` (where `min_val` is the previous summand). That enforces non-decreasing order so each unique partition is visited once.

**Step-by-step trace for `n = 4`:** Start with `backtrack(remaining=4, min_val=1, path=[])`:

1. Try `v = 1` -> `remaining = 3, path = [1]`:
   * Try `v = 1` -> `remaining = 2, path = [1, 1]` -> try `v = 1` -> `[1, 1, 1]` -> try `v = 1` -> `[1, 1, 1, 1]` (hit `0`!).
   * Backtrack to `[1, 1]`, try `v = 2` -> `[1, 1, 2]` (hit `0`!). Skipping `v = 3` (`> 2`).
   * Backtrack to `[1]`, try `v = 2` -> `remaining = 1, min_val = 2` -> loop `range(2, 2)` is empty, so `[1, 2, 1]` is pruned automatically!
   * Try `v = 3` -> `[1, 3]` (hit `0`!).
2. Try `v = 2` -> `remaining = 2, path = [2]`:
   * Loop starts at `min_val = 2` (skipping `1`, avoiding `[2, 1, 1]`): try `v = 2` -> `[2, 2]` (hit `0`!).
3. Try `v = 3` -> `remaining = 1, min_val = 3` -> pruned (`3 > 1`).
4. Try `v = 4` -> `[4]` (hit `0`!).

```python
def integer_partitions(n: int) -> list[list[int]]:
    """Return all unique partitions of positive integer n in non-decreasing order."""
    results: list[list[int]] = []

    def backtrack(remaining: int, min_val: int, current: list[int]) -> None:
        if remaining == 0:
            results.append(current[:])
            return
        for num in range(min_val, remaining + 1):
            current.append(num)
            backtrack(remaining - num, num, current)
            current.pop()

    backtrack(n, 1, [])
    return results


# Example usage
print(integer_partitions(4))
# [[1, 1, 1, 1], [1, 1, 2], [1, 3], [2, 2], [4]]
```

* **Time Complexity:** $$O(p(n) \cdot n)$$, where $$p(n)$$ is the partition function (which grows exponentially, asymptotically $$\sim \frac{1}{4n\sqrt{3}} e^{\pi \sqrt{2n/3}}$$), since each partition of up to $$n$$ parts is copied into `results`.
* **Space Complexity:** $$O(n)$$ auxiliary recursion stack space (excluding the output list of size $$O(p(n) \cdot n)$$).

</details>

<details>

<summary>[ROBINHOOD] Sum of Consecutive Numbers</summary>

Given a positive integer $$n$$, count how many sequences of one or more consecutive positive integers sum to $$n$$. Can you solve it in linear time or better?

For example, for `n = 9`, return `3`, corresponding to `[2, 3, 4]`, `[4, 5]`, and `[9]`.

**Answer**

To solve this in **sub-linear** $$O(\sqrt{n})$$ **time**, express a sequence of $$k \ge 1$$ consecutive positive integers starting at $$a \ge 1$$ using the arithmetic series sum formula:

1. **Sum of** $$k$$ **consecutive integers starting at** $$a$$**:**

$$n = a + (a + 1) + \dots + (a + k - 1) = k\left(a + \frac{k - 1}{2}\right) = ka + \frac{k(k - 1)}{2}$$

2. **Solve for** $$ka$$**:**

$$ka = n - \frac{k(k - 1)}{2}$$

3. **Check when a valid integer** $$a \ge 1$$ **exists for length** $$k$$**:**
   * Since $$a \ge 1$$ and $$k \ge 1$$, we need $$n - \frac{k(k - 1)}{2} > 0$$ (which bounds $$k$$ to $$O(\sqrt{n})$$).
   * For $$a$$ to be a whole integer, $$\left(n - \frac{k(k - 1)}{2}\right) \bmod k == 0$$.
4. **Worked trace for `n = 9`:**
   * `k = 1`: $$9 - 0 = 9$$, divisible by `1` → `a = 9` → `[9]`
   * `k = 2`: $$9 - 1 = 8$$, divisible by `2` → `a = 4` → `[4, 5]`
   * `k = 3`: $$9 - 3 = 6$$, divisible by `3` → `a = 2` → `[2, 3, 4]`
   * `k = 4`: $$9 - 6 = 3$$, NOT divisible by `4` (skip)
   * `k = 5`: $$\frac{5 \times 4}{2} = 10 \ge 9$$ → stop. Total = `3`.

_(Alternatively, a sliding-window / two-pointer scan over `1..n` solves it in_ $$O(n)$$ _time and_ $$O(1)$$ _space.)_

```python
def count_consecutive_sums(n: int) -> int:
    """Count sequences of consecutive positive integers summing to n in O(sqrt(n)) time."""
    count = 0
    k = 1
    while k * (k - 1) // 2 < n:
        remainder = n - k * (k - 1) // 2
        if remainder % k == 0:
            count += 1
        k += 1
    return count


# Example usage
print(count_consecutive_sums(9))   # 3 -> [9], [4, 5], [2, 3, 4]
print(count_consecutive_sums(15))  # 4 -> [15], [7, 8], [4, 5, 6], [1, 2, 3, 4, 5]
```

* **Time Complexity:** $$O(\sqrt{n})$$, since the loop terminates once $$k(k - 1)/2 \ge n$$.
* **Space Complexity:** $$O(1)$$.

</details>

<details>

<summary>[AMAZON] Array Intersection</summary>

Given two integer lists `a` and `b`, return a list containing the unique values that appear in both arrays.

For example, if `a = [1, 2, 3, 4, 5]` and `b = [0, 1, 3, 7]`, return `[1, 3]` (in any order).

**Answer**

The brute-force nested loop checks every pair for $$O(NM)$$ misery. Python sets turn membership checks into $$O(1)$$ hash lookups—like checking a VIP guest list instead of asking everyone in the room for their ID one by one. Converting both lists to sets and scanning the _smaller_ set against the larger one keeps work minimal.

**Dry-run trace:** `a = [1, 2, 3, 4, 5]`, `b = [0, 1, 3, 7]`

1. `set_a = {1, 2, 3, 4, 5}` (size 5), `set_b = {0, 1, 3, 7}` (size 4).
2. Swap references so `set_a` is the smaller set `{0, 1, 3, 7}`.
3. Check each item of `{0, 1, 3, 7}` against `{1, 2, 3, 4, 5}`: `0` (no), `1` (yes), `3` (yes), `7` (no).
4. Result: `[1, 3]`.

```python
def array_intersection(a: list[int], b: list[int]) -> list[int]:
    """Return unique elements present in both lists."""
    set_a, set_b = set(a), set(b)
    if len(set_a) > len(set_b):
        set_a, set_b = set_b, set_a
    return [x for x in set_a if x in set_b]


assert set(array_intersection([1, 2, 3, 4, 5], [0, 1, 3, 7])) == {1, 3}
```

* **Time Complexity:** $$O(N + M)$$, where $$N = |a|$$ and $$M = |b|$$, to build the sets and probe the smaller one.
* **Space Complexity:** $$O(N + M)$$ to store the deduplicated sets.

</details>

<details>

<summary>[D.E. SHAW] Maximum Product of Three Numbers</summary>

Given an integer array containing at least three elements, find the largest product achievable by multiplying any three numbers from the array.

For example:

* Input: `[1, 3, 4, 5]` -> Output: `60`
* Input: `[-2, -4, 5, 3]` -> Output: `40`

**Answer**

If every number were positive, you could grab the three largest numbers and call it a day. Negative numbers are the classic plot twist here: two huge negative numbers multiplied together flip positive (`(-2) * (-4) * 5 = 40`), beating `5 * 3 * (-2)`. So the winner is always the maximum of two candidates:

$$\max(\text{max}_1 \cdot \text{max}_2 \cdot \text{max}_3,\; \text{min}_1 \cdot \text{min}_2 \cdot \text{max}_1)$$

Using `heapq.nlargest(3, ...)` and `heapq.nsmallest(2, ...)` grabs those five boundary numbers in a single linear pass without paying $$O(N \log N)$$ to sort the entire array.

**Dry-run trace:** `nums = [-2, -4, 5, 3]`

1. `top3 = [5, 3, -2]` (product $$5 \times 3 \times (-2) = -30$$).
2. `bot2 = [-4, -2]`.
3. Two-negatives-plus-max candidate: $$(-4) \times (-2) \times 5 = 40$$.
4. `max(-30, 40) = 40`.

```python
import heapq


def max_product_of_three(nums: list[int]) -> int:
    """Return the largest product of any three numbers in nums."""
    if len(nums) < 3:
        raise ValueError("Need at least 3 numbers.")
    top3 = heapq.nlargest(3, nums)
    bot2 = heapq.nsmallest(2, nums)
    return max(top3[0] * top3[1] * top3[2], bot2[0] * bot2[1] * top3[0])


assert max_product_of_three([1, 3, 4, 5]) == 60
assert max_product_of_three([-2, -4, 5, 3]) == 40
```

* **Time Complexity:** $$O(N)$$, since finding a fixed top-3 and bottom-2 takes linear time.
* **Space Complexity:** $$O(1)$$ auxiliary memory.

</details>

<details>

<summary>[FACEBOOK] K Closest Points to the Origin</summary>

Given a list of 2D coordinates `points` and an integer `k`, return the `k` points closest to the origin $$(0, 0)$$ by Euclidean distance.

For example, given `points = [[2, -1], [3, 2], [4, 1], [-1, -1], [-2, 2]]` and `k = 3`, the 3 closest points are `[[-1, -1], [2, -1], [-2, 2]]`.

**Answer**

Two neat tricks make this fast and clean:

1. **Skip the square root:** Since $$d = \sqrt{x^2 + y^2}$$ is strictly increasing for non-negative values, comparing squared distances $$x^2 + y^2$$ gives the exact same ranking without floating-point rounding.
2. **Use a size-`k` max-heap:** Instead of sorting all $$N$$ points in $$O(N \log N)$$ time, keep a bounded heap of the `k` closest points seen so far (negating `dist_sq` because Python's `heapq` is a min-heap). Whenever a closer point arrives, kick out the farthest point sitting at the root.

**Dry-run trace:** `points = [[2, -1], [3, 2], [4, 1], [-1, -1], [-2, 2]]`, `k = 3`

1. Push `[2, -1]` ($$d^2=5$$), `[3, 2]` ($$d^2=13$$), `[4, 1]` ($$d^2=17$$). Heap root holds `4, 1` with $$d^2=17$$.
2. See `[-1, -1]` ($$d^2=2 < 17$$): replace `[4, 1]`. New root is `[3, 2]` ($$d^2=13$$).
3. See `[-2, 2]` ($$d^2=8 < 13$$): replace `[3, 2]`. Final heap holds `[-1, -1]` (2), `[2, -1]` (5), `[-2, 2]` (8).

```python
import heapq


def k_closest_points(points: list[list[int]], k: int) -> list[list[int]]:
    """Return the k points closest to (0, 0) using a bounded max-heap."""
    if k <= 0:
        return []
    max_heap: list[tuple[int, list[int]]] = []
    for x, y in points:
        dist_sq = x * x + y * y
        if len(max_heap) < k:
            heapq.heappush(max_heap, (-dist_sq, [x, y]))
        elif dist_sq < -max_heap[0][0]:
            heapq.heapreplace(max_heap, (-dist_sq, [x, y]))
    return [pt for _, pt in sorted(max_heap, key=lambda item: -item[0])]


assert k_closest_points([[2, -1], [3, 2], [4, 1], [-1, -1], [-2, 2]], 3) == [
    [-1, -1],
    [2, -1],
    [-2, 2],
]
```

* **Time Complexity:** $$O(N \log k)$$ for scanning $$N$$ points against a size-`k` heap (plus $$O(k \log k)$$ if returning sorted).
* **Space Complexity:** $$O(k)$$ for the heap.

</details>

<details>

<summary>[GOOGLE] K-th Smallest Element in a Sorted Matrix</summary>

Given an $$n \times n$$ matrix where every row and every column is sorted in ascending order, return the $$k$$-th smallest element in the matrix.

For example, for `matrix = [[1, 3, 9], [2, 5, 10], [6, 8, 11]]` and `k = 4`, return `5` (the sorted sequence begins `1, 2, 3, 5, ...`).

**Answer**

Think of the matrix as $$n$$ sorted lists stacked vertically. You never need to dump all $$n^2$$ numbers into a heap or sort them! Any candidate beyond row $$k - 1$$ already has at least $$k$$ smaller-or-equal elements above it, so we only seed a min-heap with the first element of the top $$\min(n, k)$$ rows. Each time we pop the smallest value at `(r, c)`, we push its right neighbor `(r, c + 1)`. The $$k$$-th value popped is our answer.

**Dry-run trace:** `matrix = [[1, 3, 9], [2, 5, 10], [6, 8, 11]]`, `k = 4`

1. Initial heap (column 0): `[(1, r=0, c=0), (2, r=1, c=0), (6, r=2, c=0)]`.
2. Pop #1: `1` -> push `(3, r=0, c=1)`.
3. Pop #2: `2` -> push `(5, r=1, c=1)`.
4. Pop #3: `3` -> push `(9, r=0, c=2)`.
5. Pop #4: `5` -> `k = 4` reached, return `5`!

```python
import heapq


def kth_smallest_in_matrix(matrix: list[list[int]], k: int) -> int:
    """Return the k-th smallest value in a row- and column-sorted matrix."""
    n = len(matrix)
    min_heap = [(matrix[r][0], r, 0) for r in range(min(n, k))]
    heapq.heapify(min_heap)

    val = 0
    for _ in range(k):
        val, r, c = heapq.heappop(min_heap)
        if c + 1 < len(matrix[r]):
            heapq.heappush(min_heap, (matrix[r][c + 1], r, c + 1))
    return val


assert kth_smallest_in_matrix([[1, 3, 9], [2, 5, 10], [6, 8, 11]], 4) == 5
```

* **Time Complexity:** $$O(m + k \log m)$$ where $$m = \min(n, k)$$.
* **Space Complexity:** $$O(\min(n, k))$$ for the row-frontier heap.

</details>

<details>

<summary>[AKUNA CAPITAL] Maximum Contiguous Subarray Sum</summary>

Given an integer array `nums`, find the largest sum of any contiguous subarray. If all numbers are negative, return `0` (representing an empty subarray).

For example, `nums = [-1, -3, 5, -4, 3, -6, 9, 2]` should return `11` (from `[9, 2]`).

**Answer**

This is **Kadane's Algorithm**, one of the cleanest one-pass tricks in computer science. Walk left to right maintaining a running subarray sum `curr`. The moment `curr` drops below `0`, keeping that prefix only drags down any future elements—so cut your losses and reset `curr = 0`, while tracking the highest `best` seen along the way.

**Dry-run trace:** `nums = [-1, -3, 5, -4, 3, -6, 9, 2]`

1. `-1`, `-3`: `curr` resets to `0` both times; `best = 0`.
2. `5`: `curr = 5`, `best = 5`.
3. `-4`: `curr = 1`, `best = 5`.
4. `3`: `curr = 4`, `best = 5`.
5. `-6`: `4 + (-6) = -2 < 0` -> reset `curr = 0` (`best` stays `5`).
6. `9`: `curr = 9`, `best = 9`.
7. `2`: `curr = 11`, `best = 11`. Return `11`.

```python
def max_contiguous_subarray_sum(nums: list[int]) -> int:
    """Return maximum contiguous subarray sum (0 if all elements are negative)."""
    best = 0
    curr = 0
    for x in nums:
        curr = max(0, curr + x)
        best = max(best, curr)
    return best


assert max_contiguous_subarray_sum([-1, -3, 5, -4, 3, -6, 9, 2]) == 11
assert max_contiguous_subarray_sum([-5, -2, -9]) == 0
```

* **Time Complexity:** $$O(N)$$, single pass through `nums`.
* **Space Complexity:** $$O(1)$$.

</details>

<details>

<summary>[GOOGLE] Find Peak Element</summary>

Given an array of integers where adjacent elements are distinct, a **peak element** is strictly greater than its immediate neighbors (elements at index `0` and `len(nums) - 1` only need to beat their single neighbor). Return the index of _any_ peak element.

For example, for `[3, 5, 2, 4, 1]`, valid outputs are `1` (value `5`) or `3` (value `4`).

**Answer**

A linear scan works in $$O(N)$$, but we can find a peak in $$O(\log N)$$ using binary search—even though the array is _not_ sorted! Why? Look at the slope at `mid`:

* If `nums[mid] < nums[mid + 1]`, the array is climbing uphill to the right, so a peak _must_ exist somewhere in `[mid + 1, hi]` (either it turns downward later, or hits the right boundary).
* Otherwise (`nums[mid] > nums[mid + 1]`), it slopes downward to the right, guaranteeing a peak in `[lo, mid]`.

**Dry-run trace:** `nums = [3, 5, 2, 4, 1]`

1. `lo = 0, hi = 4` -> `mid = 2` (`nums[2] = 2 < nums[3] = 4`): climb right -> `lo = 3`.
2. `lo = 3, hi = 4` -> `mid = 3` (`nums[3] = 4 > nums[4] = 1`): go left/keep `mid` -> `hi = 3`.
3. Loop ends with `lo == hi == 3` -> return `3` (value `4`, which beats `2` and `1`).

```python
def find_peak_index(nums: list[int]) -> int:
    """Return the index of any local peak in O(log N) time."""
    lo, hi = 0, len(nums) - 1
    while lo < hi:
        mid = lo + (hi - lo) // 2
        if nums[mid] < nums[mid + 1]:
            lo = mid + 1
        else:
            hi = mid
    return lo


assert find_peak_index([3, 5, 2, 4, 1]) in (1, 3)
```

* **Time Complexity:** $$O(\log N)$$.
* **Space Complexity:** $$O(1)$$.

</details>

<details>

<summary>[AMAZON] Diameter of a Binary Tree</summary>

Given the root of a binary tree, return its **diameter**—the length (number of edges) of the longest path between any two nodes in the tree. Note that this path does not have to pass through the overall root.

**Answer**

The longest path passing _through_ any given node `u` is simply the height of `u`'s left subtree plus the height of `u`'s right subtree (`left_h + right_h`). By computing subtree heights bottom-up via post-order DFS and updating a global `best` diameter at every node, we measure every possible turning point in a single traversal.

**Dry-run trace:** Consider `1` with `left = 2` (children `4`, `5`) and `right = 3`:

1. Leaves `4`, `5`, `3` each have `left_h = 0, right_h = 0`, returning height `1`.
2. At node `2`: `left_h = 1, right_h = 1` -> `best = max(0, 1 + 1) = 2`, returns height `2`.
3. At root `1`: `left_h = 2, right_h = 1` -> `best = max(2, 2 + 1) = 3`, returns height `3`.
4. Diameter is `3` (e.g., `4 -> 2 -> 1 -> 3`).

```python
class TreeNode:
    def __init__(self, val: int = 0, left: "TreeNode | None" = None, right: "TreeNode | None" = None):
        self.val = val
        self.left = left
        self.right = right


def tree_diameter(root: TreeNode | None) -> int:
    """Return the longest path length (in edges) between any two tree nodes."""
    best = 0

    def height(node: TreeNode | None) -> int:
        nonlocal best
        if node is None:
            return 0
        left_h = height(node.left)
        right_h = height(node.right)
        best = max(best, left_h + right_h)
        return 1 + max(left_h, right_h)

    height(root)
    return best


sample_tree = TreeNode(1, TreeNode(2, TreeNode(4), TreeNode(5)), TreeNode(3))
assert tree_diameter(sample_tree) == 3
```

* **Time Complexity:** $$O(N)$$, visiting each node once.
* **Space Complexity:** $$O(H)$$ for the recursion stack, where $$H$$ is tree height ($$O(\log N)$$ balanced, $$O(N)$$ skewed).

</details>

<details>

<summary>[D.E. SHAW] Constrained Random Integer Sample Summing to Target</summary>

Given a `target` sum, sample size `n`, and spread parameter `sigma`, generate a random list of `n` integers that sum to `target` while remaining within a $$\sigma$$-scaled spread around the mean $$\mu = \text{target} / n$$.

**Answer**

First, clarify the mathematical twist an interviewer loves to test: before generating the sample, the _sample standard deviation_ $$s$$ does not exist yet—in fact, by definition of variance ($$s^2 = \frac{1}{n}\sum (x_i - \bar{x})^2$$), it is mathematically impossible for all non-equal numbers to lie strictly within $$< 1$$ sample standard deviation of their mean! So we interpret `sigma` as defining an allowable integer band around $$\mu = \text{target} / n$$:

$$\text{low} = \lceil \mu - |\mu|\sigma \rceil, \qquad \text{high} = \lfloor \mu + |\mu|\sigma \rfloor$$

To guarantee **exact integer values** and an **exact sum equal to `target`** (even when `target` is not divisible by `n`), initialize the list as evenly as possible using `divmod(target, n)` and then perform random zero-sum pairwise transfers (`+1` to one index, `-1` to another) that respect `[low, high]`.

**Dry-run trace:** `target = 100, n = 10, sigma = 0.5`

1. $$\mu = 10.0$$, spread $$= 5.0$$ -> `low = 5`, `high = 15`.
2. Start balanced: `[10, 10, ..., 10]` (sum = `100`).
3. Randomly pick pairs `(i, j)`; if `res[i] < 15` and `res[j] > 5`, add `1` to `res[i]` and subtract `1` from `res[j]`.
4. Every element remains an integer in `[5, 15]` and the sum stays locked at `100`.

```python
import math
import random


def constrained_random_sample(
    target: int, n: int, sigma: float, seed: int | None = None
) -> list[int]:
    """Generate n random integers summing to target within [mean - |mean|*sigma, mean + |mean|*sigma]."""
    if n <= 0 or sigma < 0:
        raise ValueError("n must be positive and sigma must be non-negative.")

    rng = random.Random(seed)
    mean = target / n
    spread = abs(mean) * sigma if mean != 0 else sigma
    low = math.ceil(mean - spread)
    high = math.floor(mean + spread)

    base, rem = divmod(target, n)
    res = [base + (1 if i < rem else 0) for i in range(n)]
    if low > min(res) or high < max(res):
        raise ValueError("Bounds are too tight to reach the integer target.")

    if n > 1 and low < high:
        for _ in range(n * 10):
            i, j = rng.sample(range(n), 2)
            if res[i] < high and res[j] > low:
                res[i] += 1
                res[j] -= 1

    rng.shuffle(res)
    return res


sample = constrained_random_sample(100, 10, 0.5, seed=42)
assert len(sample) == 10 and sum(sample) == 100
assert all(isinstance(x, int) and 5 <= x <= 15 for x in sample)
```

* **Time Complexity:** $$O(n)$$, as both initialization and the $$10n$$ random transfers scale linearly with $$n$$.
* **Space Complexity:** $$O(n)$$ to hold the output list.

</details>

<details>

<summary>[LINKEDIN] Find All Anagram Start Indices</summary>

Given two strings `text` and `pattern`, return all starting indices in `text` whose length-`len(pattern)` substring is an anagram of `pattern`.

For example, given `text = "abcdcbac"` and `pattern = "abc"`, return `[0, 4, 5]` (matching `"abc"`, `"cba"`, and `"bac"`).

**Answer**

Re-sorting every length-$$k$$ window would burn $$O(N \cdot k \log k)$$ time. Instead, slide a fixed-size window of length $$k$$ across `text` while maintaining a live character-frequency `Counter`. On each step right, add the incoming character and decrement (or delete when zero) the outgoing character on the left. Two strings are anagrams if and only if their character frequency maps match!

**Dry-run trace:** `text = "abcdcbac"`, `pattern = "abc"` ($$k = 3$$)

* Index `0`: window `"abc"` -> matches `{a:1, b:1, c:1}` -> record `0`.
* Index `1`..`3`: `"bcd"`, `"cdc"`, `"dcb"` -> no match.
* Index `4`: window `"cba"` -> matches `{a:1, b:1, c:1}` -> record `4`.
* Index `5`: window `"bac"` -> matches `{a:1, b:1, c:1}` -> record `5`.
* Output: `[0, 4, 5]`.

```python
from collections import Counter


def find_anagram_indices(text: str, pattern: str) -> list[int]:
    """Return all start indices in text where a substring is an anagram of pattern."""
    n, k = len(text), len(pattern)
    if k > n or k == 0:
        return []

    target_counts = Counter(pattern)
    window_counts = Counter(text[:k])
    indices: list[int] = []

    if window_counts == target_counts:
        indices.append(0)

    for i in range(k, n):
        window_counts[text[i]] += 1
        left_ch = text[i - k]
        window_counts[left_ch] -= 1
        if window_counts[left_ch] == 0:
            del window_counts[left_ch]

        if window_counts == target_counts:
            indices.append(i - k + 1)

    return indices


assert find_anagram_indices("abcdcbac", "abc") == [0, 4, 5]
```

* **Time Complexity:** $$O(N \cdot |\Sigma|)$$, where $$|\Sigma|$$ is the alphabet size (e.g., at most 26 lowercase letters, so effectively $$O(N)$$).
* **Space Complexity:** $$O(|\Sigma|)$$ for the frequency counters (excluding the output list).

</details>

<details>

<summary>[YELP] Minimum Intervals to Remove to Avoid Overlaps</summary>

Given a list of intervals `[start, end]`, return the minimum number of intervals you must remove so none of the remaining intervals overlap. Touching at endpoints (like `[1, 3]` and `[3, 5]`) is allowed.

For example, given `[[1, 3], [3, 5], [2, 4], [6, 8]]`, return `1` (removing `[2, 4]`).

**Answer**

This is classic greedy interval scheduling: **sort by end time**, not start time! Whenever two intervals collide, which one should you keep? Always keep the one that **finishes earlier** because it frees up the timeline sooner and leaves maximum room for later intervals.

**Dry-run trace:** `intervals = [[1, 3], [3, 5], [2, 4], [6, 8]]`

1. Sort by end time: `[[1, 3], [2, 4], [3, 5], [6, 8]]`.
2. Keep `[1, 3]`, set `prev_end = 3`.
3. Next `[2, 4]`: `start = 2 < prev_end = 3` -> overlap! Remove it (`removals = 1`).
4. Next `[3, 5]`: `start = 3 >= 3` -> no overlap! Keep it, `prev_end = 5`.
5. Next `[6, 8]`: `start = 6 >= 5` -> keep it, `prev_end = 8`. Return `1`.

```python
def min_intervals_to_remove(intervals: list[list[int]]) -> int:
    """Return minimum intervals to drop so remaining intervals do not overlap."""
    if not intervals:
        return 0

    sorted_intervals = sorted(intervals, key=lambda iv: iv[1])
    removals = 0
    prev_end = sorted_intervals[0][1]

    for start, end in sorted_intervals[1:]:
        if start < prev_end:
            removals += 1
        else:
            prev_end = end

    return removals


assert min_intervals_to_remove([[1, 3], [3, 5], [2, 4], [6, 8]]) == 1
```

* **Time Complexity:** $$O(N \log N)$$ due to sorting.
* **Space Complexity:** $$O(N)$$ for the sorted list (or $$O(1)$$ extra if sorted in-place).

</details>

<details>

<summary>[GOLDMAN SACHS] Group Anagrams</summary>

Given an array of strings, group together all strings that are anagrams of one another.

For example, given `["abc", "abd", "cab", "bad", "bca", "acd"]`, return `[["abc", "cab", "bca"], ["abd", "bad"], ["acd"]]` (group ordering may vary).

**Answer**

Two words are anagrams if and only if sorting their characters produces the exact same canonical signature (`"cab"` -> `('a', 'b', 'c')`, `"bca"` -> `('a', 'b', 'c')`). Drop each word into a `defaultdict(list)` keyed by that tuple signature and return the dictionary values.

_(Tip: For long strings over a fixed alphabet like lowercase `a–z`, you can avoid sorting and use a 26-element character count tuple as the key to reach_ $$O(N K)$$ _time.)_

**Dry-run trace:** `["abc", "abd", "cab", "bad", "bca", "acd"]`

* `"abc"`, `"cab"`, `"bca"` all hash to key `('a', 'b', 'c')`.
* `"abd"`, `"bad"` hash to key `('a', 'b', 'd')`.
* `"acd"` hashes to key `('a', 'c', 'd')`.

```python
from collections import defaultdict


def group_anagrams(words: list[str]) -> list[list[str]]:
    """Group strings that share identical sorted character signatures."""
    groups: dict[tuple[str, ...], list[str]] = defaultdict(list)
    for word in words:
        groups[tuple(sorted(word))].append(word)
    return list(groups.values())


grouped = group_anagrams(["abc", "abd", "cab", "bad", "bca", "acd"])
assert sorted(sorted(g) for g in grouped) == [["abc", "bca", "cab"], ["abd", "bad"], ["acd"]]
```

* **Time Complexity:** $$O(N K \log K)$$, where $$N$$ is the number of strings and $$K$$ is the max string length.
* **Space Complexity:** $$O(N K)$$ to store all grouped strings.

</details>

<details>

<summary>[TWO SIGMA] Count Friend Groups</summary>

Friendship is transitive: if `A` is friends with `B` and `B` is friends with `C`, then `A`, `B`, and `C` belong to the same friend group. Given an $$n \times n$$ symmetric adjacency matrix `matrix` where `matrix[i][j] == 1` indicates a direct friendship between person `i` and person `j`, count how many distinct friend groups exist.

**Answer**

Strip away the social-network story and this is **counting connected components in an undirected graph**. Loop over every person `0..n-1`; whenever you encounter someone not yet in `visited`, run DFS (or BFS) to mark their entire connected component and increment `groups` by `1`.

**Dry-run trace:** 4 people with friendships `(0, 1)` and `(1, 2)`, and person `3` alone:

1. `i = 0` (unvisited): DFS marks `0 -> 1 -> 2`. `groups = 1`.
2. `i = 1`, `i = 2`: already visited, skip.
3. `i = 3` (unvisited): DFS marks `3`. `groups = 2`. Return `2`.

```python
def count_friend_groups(matrix: list[list[int]]) -> int:
    """Count connected components in an n x n friendship adjacency matrix."""
    n = len(matrix)
    visited = [False] * n
    groups = 0

    def dfs(person: int) -> None:
        visited[person] = True
        for other in range(n):
            if matrix[person][other] == 1 and not visited[other]:
                dfs(other)

    for i in range(n):
        if not visited[i]:
            dfs(i)
            groups += 1

    return groups


friends = [
    [1, 1, 0, 0],
    [1, 1, 1, 0],
    [0, 1, 1, 0],
    [0, 0, 0, 1],
]
assert count_friend_groups(friends) == 2
```

* **Time Complexity:** $$O(N^2)$$, since each entry in the $$N \times N$$ matrix may be inspected during traversal.
* **Space Complexity:** $$O(N)$$ for the `visited` array and recursion stack.

</details>

<details>

<summary>[WORKDAY] Remove K-th Node from the End of a Linked List</summary>

Given the `head` of a singly linked list and an integer `k`, remove the `k`-th node from the end of the list in one pass and return the updated head.

For example, for `3 -> 2 -> 5 -> 1 -> 4` and `k = 3`, removing `5` yields `3 -> 2 -> 1 -> 4`.

**Answer**

Avoid caching nodes in an $$O(N)$$ dictionary or doing two passes! Combine two classic linked list tools:

1. **Dummy head:** Attach `dummy = ListNode(0, head)` so even removing the very first node (`head`) works identically to removing any middle node.
2. **Fixed-gap two pointers:** Advance `fast` by `k` steps ahead of `slow`. Then move both together until `fast.next is None` (the tail). At that exact moment, `slow` sits right _before_ the node to delete, so `slow.next = slow.next.next` snips it cleanly in $$O(1)$$ space.

**Dry-run trace:** `dummy(0) -> 3 -> 2 -> 5 -> 1 -> 4`, `k = 3`

1. Move `fast` 3 steps: `fast` lands on `5`, `slow` is still at `dummy(0)`.
2. Advance both until `fast.next is None`:
   * Step 1: `slow` at `3`, `fast` at `1`.
   * Step 2: `slow` at `2`, `fast` at `4` (`fast.next is None`, stop!).
3. Rewire `slow.next = slow.next.next`: node `2` now points past `5` directly to `1`. Return `dummy.next` (`3 -> 2 -> 1 -> 4`).

```python
class ListNode:
    def __init__(self, val: int = 0, next: "ListNode | None" = None):
        self.val = val
        self.next = next


def remove_kth_from_end(head: ListNode | None, k: int) -> ListNode | None:
    """Remove the k-th node from the end in one pass using O(1) extra space."""
    dummy = ListNode(0, head)
    fast = slow = dummy

    for _ in range(k):
        if fast.next is None:
            return head
        fast = fast.next

    while fast.next is not None:
        fast = fast.next
        slow = slow.next

    if slow.next is not None:
        slow.next = slow.next.next
    return dummy.next
```

* **Time Complexity:** $$O(N)$$, single pass over the list.
* **Space Complexity:** $$O(1)$$.

</details>

<details>

<summary>[PALANTIR] Minimum Remove to Make Valid Parentheses</summary>

Given a string `s` consisting of lowercase letters and `'('` / `')'` characters, delete the minimum number of parentheses so that the resulting string is valid.

For example, `")a(b((cd)e(f)g)"` should return `"ab((cd)e(f)g)"` (or an equivalent valid string removing the single stray `')'` and stray `'('`).

**Answer**

Which parentheses _must_ go? Only the unmatched ones! Scan left to right with a stack storing indices of open `'('`:

* On `'('`: push its index onto `open_stack`.
* On `')'`: if `open_stack` is non-empty, pop the matching `'('`. Otherwise, this `')'` has no partner—add its index to `drop_indices`.
* After the loop, any indices still stranded in `open_stack` are unmatched `'('`—add them to `drop_indices` too, then rebuild the string skipping `drop_indices`.

**Dry-run trace:** `")a(b((cd)e(f)g)"`

* Index `0` `')'`: stack empty -> `drop = {0}`.
* Index `2` `'('`, `4` `'('`, `5` `'('`: `stack = [2, 4, 5]`.
* Index `8` `')'`: pops `5`. Index `10` `'('`: `stack = [2, 4, 10]`. Index `12` `')'`: pops `10`. Index `14` `')'`: pops `4`.
* End of string: `open_stack` still holds `[2]`, so `drop = {0, 2}`. Skipping indices `0` and `2` leaves `"ab((cd)e(f)g)"`.

```python
def min_remove_valid_parens(s: str) -> str:
    """Remove the fewest parentheses needed to make s valid."""
    open_stack: list[int] = []
    drop_indices: set[int] = set()

    for i, ch in enumerate(s):
        if ch == "(":
            open_stack.append(i)
        elif ch == ")":
            if open_stack:
                open_stack.pop()
            else:
                drop_indices.add(i)

    drop_indices.update(open_stack)
    return "".join(ch for i, ch in enumerate(s) if i not in drop_indices)


assert min_remove_valid_parens(")a(b((cd)e(f)g)") == "ab((cd)e(f)g)"
```

* **Time Complexity:** $$O(N)$$, two linear passes over `s`.
* **Space Complexity:** $$O(N)$$ for the stack, drop set, and output string.

</details>

<details>

<summary>[CITADEL] All Permutations of Distinct Integers</summary>

Given a list of distinct integers `nums`, return all possible permutations.

For example, `nums = [2, 3, 4]` produces `[[2, 3, 4], [2, 4, 3], [3, 2, 4], [3, 4, 2], [4, 2, 3], [4, 3, 2]]`.

**Answer**

Use **in-place backtracking**: at recursion depth `start`, every index `i` from `start` to `len(arr) - 1` gets a turn sitting in slot `start`. Swap `arr[start]` with `arr[i]`, recurse on `start + 1`, and swap them back afterward to restore the state cleanly without allocating sliced sub-lists at every call.

**Dry-run trace:** `nums = [2, 3, 4]`

* Fix `start = 0`:
  * Keep `2` at index 0 -> recurse `[3, 4]`: yields `[2, 3, 4]` and (after swapping `3` & `4`) `[2, 4, 3]`.
  * Swap `2` with `3` -> `[3, 2, 4]`, recurse `[2, 4]`: yields `[3, 2, 4]`, `[3, 4, 2]`. Swap back.
  * Swap `2` with `4` -> `[4, 3, 2]`, recurse `[3, 2]`: yields `[4, 3, 2]`, `[4, 2, 3]`. Swap back.

```python
def permute(nums: list[int]) -> list[list[int]]:
    """Generate all permutations of distinct integers via in-place backtracking."""
    res: list[list[int]] = []
    arr = nums[:]

    def backtrack(start: int) -> None:
        if start == len(arr):
            res.append(arr[:])
            return
        for i in range(start, len(arr)):
            arr[start], arr[i] = arr[i], arr[start]
            backtrack(start + 1)
            arr[start], arr[i] = arr[i], arr[start]

    backtrack(0)
    return res


assert len(permute([2, 3, 4])) == 6
```

* **Time Complexity:** $$O(N \cdot N!)$$, since there are $$N!$$ permutations and each copy takes $$O(N)$$.
* **Space Complexity:** $$O(N)$$ auxiliary call-stack space (excluding the $$O(N \cdot N!)$$ output).

</details>

<details>

<summary>[AMAZON] Longest Common Subarray Length</summary>

Given two integer arrays `a` and `b`, find the length of the longest **contiguous** subarray that appears in both.

For example, `a = [1, 3, 5, 6, 7]` and `b = [2, 4, 3, 5, 6]` should return `3` (matching `[3, 5, 6]`).

**Answer**

Watch the wording carefully: _subarray_ means contiguous (unlike _subsequence_). Let $$\text{dp}[i][j]$$ denote the length of the longest common subarray ending right at `a[i - 1]` and `b[j - 1]`. Whenever `a[i - 1] == b[j - 1]`, it extends the match ending at `(i - 1, j - 1)` by `1`; otherwise, the streak resets immediately to `0`.

Because each row only reads from the previous row, iterating inner index `j` **backward** collapses the 2D table down to a 1D array of size $$\min(|a|, |b|) + 1$$!

**Dry-run trace:** `a = [1, 3, 5, 6, 7]`, `b = [2, 4, 3, 5, 6]`

* `x = 1`: no match -> `dp = [0, 0, 0, 0, 0, 0]`.
* `x = 3`: matches `b[2]` -> `dp[3] = 1` (`best = 1`).
* `x = 5`: matches `b[3]` -> `dp[4] = dp[3] + 1 = 2` (`best = 2`).
* `x = 6`: matches `b[4]` -> `dp[5] = dp[4] + 1 = 3` (`best = 3`).
* `x = 7`: no match -> resets to `0`. Final `best = 3`.

```python
def longest_common_subarray(a: list[int], b: list[int]) -> int:
    """Return length of the longest contiguous subarray shared by a and b."""
    if len(a) < len(b):
        a, b = b, a

    dp = [0] * (len(b) + 1)
    best = 0
    for x in a:
        for j in range(len(b), 0, -1):
            if x == b[j - 1]:
                dp[j] = dp[j - 1] + 1
                if dp[j] > best:
                    best = dp[j]
            else:
                dp[j] = 0
    return best


assert longest_common_subarray([1, 3, 5, 6, 7], [2, 4, 3, 5, 6]) == 3
```

* **Time Complexity:** $$O(M \cdot N)$$, where $$M = |a|$$ and $$N = |b|$$.
* **Space Complexity:** $$O(\min(M, N))$$ using the rolling 1D array.

</details>

<details>

<summary>[FACEBOOK] All Combinations of K Numbers from 1 to N</summary>

Given two integers `n` and `k`, return all possible combinations of `k` distinct numbers chosen from `1..n`.

For example, `n = 3, k = 2` returns `[[1, 2], [1, 3], [2, 3]]`.

**Answer**

Use **backtracking with an upper-bound prune**: to avoid duplicate orderings like `[2, 1]`, only pick numbers strictly greater than the previous choice (`start`). Even better, if we still need `needed = k - len(path)` numbers, there is no point starting at any `num` where fewer than `needed` numbers remain in `num..n`—so stop the loop at `n - needed + 1`!

**Dry-run trace:** `n = 3, k = 2`

1. `path = []`, `needed = 2`: loop `num` in `1..2` (pruning `3` since `3..3` has only 1 number!).
2. Pick `1` -> `path = [1]`, `needed = 1`: loop `num` in `2..3` -> yields `[1, 2]`, `[1, 3]`.
3. Pick `2` -> `path = [2]`, `needed = 1`: loop `num` in `3..3` -> yields `[2, 3]`.
4. Result: `[[1, 2], [1, 3], [2, 3]]`.

```python
def combine(n: int, k: int) -> list[list[int]]:
    """Return all k-element combinations from 1..n using pruned backtracking."""
    res: list[list[int]] = []
    path: list[int] = []

    def backtrack(start: int) -> None:
        if len(path) == k:
            res.append(path[:])
            return
        needed = k - len(path)
        for num in range(start, n - needed + 2):
            path.append(num)
            backtrack(num + 1)
            path.pop()

    backtrack(1)
    return res


assert combine(3, 2) == [[1, 2], [1, 3], [2, 3]]
```

* **Time Complexity:** $$O\!\left(k \binom{n}{k}\right)$$, since there are $$\binom{n}{k}$$ combinations and copying each takes $$O(k)$$.
* **Space Complexity:** $$O(k)$$ auxiliary recursion stack space (excluding output).

</details>

<details>

<summary>[CITADEL] Longest Valid Parentheses Substring</summary>

Given a string containing only `'('` and `')'`, return the length of the longest contiguous well-formed parentheses substring.

For example, `")(())("` should return `4` (from `"(())"`).

**Answer**

Push **indices** onto a stack, seeded with a sneaky sentinel `-1` at the bottom! Whenever you pop a matching `'('` at a `')'`, the new top of the stack `stack[-1]` is the index of the _last unmatched boundary_ just before the current valid streak—so `i - stack[-1]` instantly gives the valid substring length! If popping empties the stack (meaning `')'` had no partner), push `i` to act as the fresh boundary sentinel.

**Dry-run trace:** `s = ")(())("`

* Start: `stack = [-1]`, `best = 0`.
* `i = 0` (`')'`): pop `-1`, stack empty -> push boundary `0`: `stack = [0]`.
* `i = 1` (`'('`): push `1` -> `stack = [0, 1]`.
* `i = 2` (`'('`): push `2` -> `stack = [0, 1, 2]`.
* `i = 3` (`')'`): pop `2` -> `stack = [0, 1]` -> `best = max(0, 3 - 1) = 2`.
* `i = 4` (`')'`): pop `1` -> `stack = [0]` -> `best = max(2, 4 - 0) = 4`.
* `i = 5` (`'('`): push `5` -> `stack = [0, 5]`. Return `4`.

```python
def longest_valid_parentheses(s: str) -> int:
    """Return length of the longest contiguous valid parentheses substring."""
    stack = [-1]
    best = 0
    for i, ch in enumerate(s):
        if ch == "(":
            stack.append(i)
        else:
            stack.pop()
            if not stack:
                stack.append(i)
            else:
                best = max(best, i - stack[-1])
    return best


assert longest_valid_parentheses(")(())(") == 4
```

* **Time Complexity:** $$O(N)$$.
* **Space Complexity:** $$O(N)$$ in the worst case (all `'('`).

</details>

<details>

<summary>[BLOOMBERG] Longest Increasing Path in a Matrix</summary>

Given an $$m \times n$$ integer matrix, find the length of the longest strictly increasing path moving along the four cardinal directions (up, down, left, right).

For example, in `[[9, 9, 4], [6, 6, 8], [2, 1, 1]]`, return `4` (along `1 -> 2 -> 6 -> 9`).

**Answer**

Because paths must be **strictly increasing**, you can never revisit a cell—making the grid's transition graph a **Directed Acyclic Graph (DAG)**! That means plain DFS with **memoization** (`@lru_cache`) needs no `visited` set at all: once we compute the longest increasing path starting from cell `(r, c)`, we cache it and reuse it in $$O(1)$$ whenever another path walks into `(r, c)`.

**Dry-run trace:** `[[9, 9, 4], [6, 6, 8], [2, 1, 1]]`

* `dfs(0, 0)` (value `9`): no neighbor `> 9` -> caches `1`.
* `dfs(1, 0)` (value `6`): can step up to `9` (`1`) -> caches `1 + 1 = 2`.
* `dfs(2, 0)` (value `2`): can step up to `6` (`2`) -> caches `1 + 2 = 3`.
* `dfs(2, 1)` (value `1`): can step left to `2` (`3`) -> caches `1 + 3 = 4`. Overall max = `4`.

```python
from functools import lru_cache


def longest_increasing_path(matrix: list[list[int]]) -> int:
    """Find the longest strictly increasing path in a 2D grid via memoized DFS."""
    if not matrix or not matrix[0]:
        return 0
    rows, cols = len(matrix), len(matrix[0])

    @lru_cache(maxsize=None)
    def dfs(r: int, c: int) -> int:
        best_next = 0
        for dr, dc in ((-1, 0), (1, 0), (0, -1), (0, 1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and matrix[nr][nc] > matrix[r][c]:
                best_next = max(best_next, dfs(nr, nc))
        return 1 + best_next

    return max(dfs(r, c) for r in range(rows) for c in range(cols))


assert longest_increasing_path([[9, 9, 4], [6, 6, 8], [2, 1, 1]]) == 4
```

* **Time Complexity:** $$O(M \cdot N)$$, because each cell's DFS state is computed once and cached.
* **Space Complexity:** $$O(M \cdot N)$$ for the memoization cache and recursion depth.

</details>

<details>

<summary>[CITADEL] Median from a Data Stream</summary>

Design a class supporting two operations on a continuous stream of integers:

* `add_num(num)`: insert a new integer from the stream.
* `find_median()`: return the median of all numbers inserted so far.

**Answer**

Re-sorting on every query wastes $$O(N \log N)$$ time. Instead, split the stream down the middle using **two balanced heaps**:

* `low_max_heap`: stores the smaller half of numbers (negated so Python's min-heap acts as a max-heap, giving $$O(1)$$ access to the largest item in the lower half).
* `high_min_heap`: stores the larger half of numbers (giving $$O(1)$$ access to the smallest item in the upper half).

Keep their sizes balanced so `len(low_max_heap)` is always equal to `len(high_min_heap)` or `len(high_min_heap) + 1`. Then the median is sitting right on the tips of the two heaps!

**Dry-run trace:** Insert `5, 15, 1, 3`

1. `add(5)`: push `-5` to `low`, move `5` to `high`, rebalance -> `low = [-5]`, `high = []`. Median = `5.0`.
2. `add(15)`: `low = [-5]`, `high = [15]`. Median = `(5 + 15) / 2 = 10.0`.
3. `add(1)`: `low = [-5, -1]`, `high = [15]`. Median = `5.0`.
4. `add(3)`: `low = [-3, -1]`, `high = [5, 15]`. Median = `(3 + 5) / 2 = 4.0`.

```python
import heapq


class StreamMedianFinder:
    """Maintain running median over an integer stream using two balanced heaps."""

    def __init__(self) -> None:
        self.low_max_heap: list[int] = []   # Negated values for max-heap behavior
        self.high_min_heap: list[int] = []

    def add_num(self, num: int) -> None:
        heapq.heappush(self.low_max_heap, -num)
        heapq.heappush(self.high_min_heap, -heapq.heappop(self.low_max_heap))
        if len(self.high_min_heap) > len(self.low_max_heap):
            heapq.heappush(self.low_max_heap, -heapq.heappop(self.high_min_heap))

    def find_median(self) -> float:
        if len(self.low_max_heap) > len(self.high_min_heap):
            return float(-self.low_max_heap[0])
        return (-self.low_max_heap[0] + self.high_min_heap[0]) / 2.0


mf = StreamMedianFinder()
for val in [5, 15, 1, 3]:
    mf.add_num(val)
assert mf.find_median() == 4.0
```

* **Time Complexity:** $$O(\log N)$$ per `add_num`, $$O(1)$$ per `find_median`.
* **Space Complexity:** $$O(N)$$ to store all streamed numbers across both heaps.

</details>

<details>

<summary>[TWO SIGMA] Wildcard Pattern Matching</summary>

Given an input string `text` (lowercase `a–z`) and a wildcard `pattern` containing `a–z`, `'?'` (matches any single character), and `'*'` (matches zero or more characters), return `True` if `pattern` matches the entire `text`.

For example, `text = "abcdba"` matches `"a*c?*"`, whereas `"b*c?*"` returns `False`.

**Answer**

Define `dp[i][j]` as whether `text[:i]` matches `pattern[:j]`:

* **Base cases:** `dp[0][0] = True`, and for `i = 0`, `dp[0][j] = dp[0][j - 1]` whenever `pattern[j - 1] == '*'` (since `'*'` can match an empty string).
* **Exact char or `'?'`:** `dp[i][j] = dp[i - 1][j - 1]`.
* **Wildcard `'*'`:** Either `'*'` matches **zero** characters (`dp[i][j - 1]`) OR `'*'` consumes `text[i - 1]` and stays active (`dp[i - 1][j]`).

**Dry-run trace:** `text = "ab"`, `pattern = "a*"`

* `dp[0][0] = True`.
* `i = 1 ('a'), j = 1 ('a')`: `'a' == 'a'` -> `dp[1][1] = dp[0][0] = True`.
* `i = 1 ('a'), j = 2 ('*')`: `dp[1][1] or dp[0][2]` -> `True`.
* `i = 2 ('b'), j = 2 ('*')`: `dp[2][1] or dp[1][2]` -> `False or True = True`. Return `True`.

```python
def wildcard_match(text: str, pattern: str) -> bool:
    """Return True if wildcard pattern (? and *) matches the entire text."""
    m, n = len(text), len(pattern)
    dp = [[False] * (n + 1) for _ in range(m + 1)]
    dp[0][0] = True

    for j in range(1, n + 1):
        if pattern[j - 1] == "*":
            dp[0][j] = dp[0][j - 1]

    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if pattern[j - 1] == "?" or pattern[j - 1] == text[i - 1]:
                dp[i][j] = dp[i - 1][j - 1]
            elif pattern[j - 1] == "*":
                dp[i][j] = dp[i][j - 1] or dp[i - 1][j]

    return dp[m][n]


assert wildcard_match("abcdba", "a*c?*") is True
assert wildcard_match("abcdba", "b*c?*") is False
```

* **Time Complexity:** $$O(M \cdot N)$$, where $$M = |\text{text}|$$ and $$N = |\text{pattern}|$$.
* **Space Complexity:** $$O(M \cdot N)$$ for the DP table (can be reduced to $$O(N)$$ with a rolling 1D row).

</details>

<details>

<summary>[CITADEL] Optimal Fire Station Location (Geometric Median)</summary>

A town has $$n$$ houses at 2D coordinates $$(x_i, y_i)$$. Find the coordinates $$(x, y)$$ for a new fire station that minimize the sum of Euclidean distances to every house.

**Answer**

Here is the classic math trap: if we were minimizing _squared_ distances, the answer would simply be the mean/centroid $$(\bar{x}, \bar{y})$$. Because we are minimizing **unsquared Euclidean distances**:

$$L(x, y) = \sum_{i=1}^{n} \sqrt{(x - x_i)^2 + (y - y_i)^2}$$

there is no closed-form formula—we are solving for the **Geometric Median** (also called the Fermat–Weber point). Fortunately, $$L(x, y)$$ is strictly convex (unless all houses are collinear), so starting from the centroid and iterating **Weiszfeld's algorithm** (an IRLS fixed-point update derived directly from setting $$\nabla L = 0$$):

$$(x^{(t+1)}, y^{(t+1)}) = \left(\frac{\sum_i x_i / d_i}{\sum_i 1 / d_i},\; \frac{\sum_i y_i / d_i}{\sum_i 1 / d_i}\right), \quad d_i = \sqrt{(x^{(t)} - x_i)^2 + (y^{(t)} - y_i)^2}$$

converges smoothly without learning-rate tuning headaches!

**Dry-run trace:** Houses at `[(0, 0), (0, 1), (1, 0), (10, 10)]`

1. Centroid starts at `(2.75, 2.75)` (total distance `19.29`).
2. Closer houses (`1 / d_i` is larger!) pull the station strongly toward the cluster near the origin rather than letting the lone outlier at `(10, 10)` drag it away like the centroid did.
3. After \~15 Weiszfeld updates, the point converges near `(0.488, 0.488)` with total distance `15.44`—beating the centroid by almost `4` units!

```python
import math


def optimal_fire_station(
    houses: list[tuple[float, float]], tol: float = 1e-6, max_iters: int = 10_000
) -> tuple[float, float]:
    """Find the geometric median minimizing sum of Euclidean distances via Weiszfeld's algorithm."""
    if not houses:
        raise ValueError("houses list cannot be empty.")

    x = sum(hx for hx, _ in houses) / len(houses)
    y = sum(hy for _, hy in houses) / len(houses)

    for _ in range(max_iters):
        num_x = num_y = denom = 0.0
        for hx, hy in houses:
            dist = math.hypot(x - hx, y - hy)
            if dist < 1e-12:
                return (hx, hy)
            w = 1.0 / dist
            num_x += hx * w
            num_y += hy * w
            denom += w

        next_x, next_y = num_x / denom, num_y / denom
        if math.hypot(next_x - x, next_y - y) < tol:
            return (next_x, next_y)
        x, y = next_x, next_y

    return (x, y)


station = optimal_fire_station([(0, 0), (0, 2), (2, 0), (2, 2)])
assert abs(station[0] - 1.0) < 1e-5 and abs(station[1] - 1.0) < 1e-5
```

* **Time Complexity:** $$O(T \cdot N)$$, where $$N$$ is the number of houses and $$T$$ is the number of iterations until tolerance `tol` is met.
* **Space Complexity:** $$O(1)$$ auxiliary space.

</details>

<details>

<summary>[AMAZON] Loyal Customers Across Two Days of Clickstream Logs</summary>

You are given two daily clickstream log files (`day1_logs` and `day2_logs`), where each log entry is `(timestamp, page_id, customer_id)`. Return all **loyal customers**, defined as customers who:
1. Visited the website on **both** Day 1 and Day 2, **and**
2. Visited at least **two distinct pages total** across the two days (repeating the same page twice does not count!).

Compare the $$O(n)$$ hash-map approach with the $$O(n \log n)$$ external-sort two-pointer approach when logs exceed RAM.

**Answer**

First notice the two subtle edge cases interviewers test here: (1) **"at least 2 unique pages total"** across both days (so visiting `p1` on Day 1 and `p2` on Day 2 qualifies, whereas `p1` twice on Day 1 + `p1` once on Day 2 does **not**), and (2) **memory optimization**: we only need to store Day 1 in a map `customer_id -> set(page_id)` capped at **2 pages**, then stream Day 2 without storing Day 2 in RAM at all!

1. **In-Memory Streaming Pass — $$O(N_1 + N_2)$$ Time, $$O(U_1)$$ Space:**
   * Read `day1_logs` into `day1_pages[cid]`, stopping additions once `len(day1_pages[cid]) == 2`.
   * Stream `day2_logs`: if `cid` is in `day1_pages` and not yet marked loyal, `cid` is loyal iff `len(day1_pages[cid]) >= 2` OR `page_id not in day1_pages[cid]`.
2. **External-Sort Two-Pointer Alternative (When Logs Don't Fit in RAM):**
   * Externally sort both files by `(customer_id, page_id)` in $$O(N \log N)$$ time and $$O(1)$$ extra RAM, then run a classic **two-pointer merge** across customers (and an inner two-pointer scan to count distinct `page_id`s).

**Step-by-step worked trace:**
* Day 1 logs: `(101, "home")`, `(101, "home")`, `(102, "cart")`, `(102, "item")`, `(103, "home")`.
  * `day1_pages` becomes `{101: {"home"}, 102: {"cart", "item"}, 103: {"home"}}`.
* Stream Day 2 logs:
  * `(101, "home")`: `101` has 1 Day-1 page (`"home"`), and `"home"` is already in its set → not loyal yet.
  * `(101, "checkout")`: `"checkout"` is **not** in `{"home"}` → total distinct pages is now 2 → `101` is **loyal**!
  * `(102, "cart")`: `102` already had 2 pages on Day 1 (`len >= 2`) → `102` is **loyal**!
  * `(103, "home")`: `"home"` matches Day 1's only page → `103` is **not** loyal.
* Result: `[101, 102]`.

```python
def find_loyal_customers(
    day1_logs: list[tuple[int, str, int]],
    day2_logs: list[tuple[int, str, int]],
) -> list[int]:
    """Return sorted customer IDs active on both days with >= 2 distinct pages total."""
    day1_pages: dict[int, set[str]] = {}
    for _, page_id, cust_id in day1_logs:
        pages = day1_pages.setdefault(cust_id, set())
        if len(pages) < 2:
            pages.add(page_id)

    loyal: set[int] = set()
    for _, page_id, cust_id in day2_logs:
        if cust_id in loyal or cust_id not in day1_pages:
            continue
        pages = day1_pages[cust_id]
        if len(pages) >= 2 or page_id not in pages:
            loyal.add(cust_id)

    return sorted(loyal)


d1 = [(1, "home", 101), (2, "home", 101), (3, "cart", 102), (4, "item", 102), (5, "home", 103)]
d2 = [(6, "home", 101), (7, "checkout", 101), (8, "cart", 102), (9, "home", 103)]
print(find_loyal_customers(d1, d2))  # [101, 102] (103 only saw "home")
```

</details>

<details>

<summary>[MICROSOFT] Uniform Random Integer 1..7 from an Unfair Coin</summary>

You are given a biased coin function `unfair_coin()` that returns `1` (Heads) with unknown probability $$p \in (0, 1)$$ and `0` (Tails) with probability $$1 - p$$. Implement a function that generates an **exact uniform random integer in `1..7`**.

**Answer**

Solve this in two clean steps:

1. **Step 1 — Debias the Coin (Von Neumann's Trick):** Flip the coin twice `(a, b)`:
   * `P(1, 0) = p(1 - p)` and `P(0, 1) = (1 - p)p` — **exact symmetry!**
   * If `a == b` (`(0, 0)` or `(1, 1)`), discard and repeat; if `a != b`, return `a` (`1` or `0`) with exact probability $$\frac{1}{2}$$.
2. **Step 2 — Rejection Sampling Over 3 Fair Bits:** Draw 3 fair bits to form a uniform integer `val` in `0..7` ($$2^3 = 8$$ outcomes). If `val < 7`, return `val + 1`; if `val == 7`, reject and redraw.

**Step-by-step worked trace:**
* To get Bit 1: coin flips `(1, 1)` → tie, discard; next pair `(0, 1)` → `0 != 1`, emit `0`.
* Repeat to get Bit 2 (`1`) and Bit 3 (`0`).
* Combine bits `(0, 1, 0)` in binary: `(0 << 2) | (1 << 1) | 0 = 2`. Since `2 < 7`, return `2 + 1 = 3`! (If we had drawn `(1, 1, 1) = 7`, we simply discard all 3 bits and draw a fresh triplet so `1..7` remain exact $$\frac{1}{7}$$ each.)

```python
import random


def unfair_coin(p: float = 0.37) -> int:
    return 1 if random.random() < p else 0


def fair_bit() -> int:
    """Generate an unbiased 0/1 bit from a biased coin via Von Neumann debiasing."""
    while True:
        a, b = unfair_coin(), unfair_coin()
        if a != b:
            return a


def rand1_to_7() -> int:
    """Sample uniformly from {1, 2, 3, 4, 5, 6, 7} using rejection sampling."""
    while True:
        val = (fair_bit() << 2) | (fair_bit() << 1) | fair_bit()
        if val < 7:
            return val + 1
```

* **Expected Iterations:** Each fair bit averages $$\frac{1}{2p(1-p)}$$ pairs of coin flips, and `rand1_to_7` accepts with probability $$\frac{7}{8}$$, giving $$O(1)$$ expected flips per sample.

</details>

<details>

<summary>[GOOGLE] Integer Square Root Without Built-In sqrt</summary>

Given a non-negative integer $$x$$, implement `int_sqrt(x)` returning $$\lfloor \sqrt{x} \rfloor$$ without using built-in exponentiation or `math.sqrt`.

**Answer**

Since $$f(m) = m^2$$ is strictly increasing on $$m \ge 0$$, **binary search** on `[1, x // 2]` finds the largest integer `mid` with `mid * mid <= x` in $$O(\log x)$$ time and $$O(1)$$ space. *(Alternatively, integer Newton's method iterates `r = (r + x // r) // 2` until `r * r <= x`.)*

**Step-by-step trace for `x = 8`:**
* Initialize `lo = 1`, `hi = 8 // 2 = 4`.
* Iteration 1: `mid = (1 + 4) // 2 = 2`, `sq = 4 < 8` → move right: `lo = 3`.
* Iteration 2: `mid = (3 + 4) // 2 = 3`, `sq = 9 > 8` → move left: `hi = 2`.
* Loop stops (`lo = 3 > hi = 2`). `hi` sits right at the largest integer with `hi * hi <= 8` → return **`2`**!

```python
def int_sqrt(x: int) -> int:
    """Return floor(sqrt(x)) for non-negative integer x in O(log x) time."""
    if x < 0:
        raise ValueError("x must be non-negative.")
    if x < 2:
        return x

    lo, hi = 1, x // 2
    while lo <= hi:
        mid = (lo + hi) // 2
        sq = mid * mid
        if sq == x:
            return mid
        if sq < x:
            lo = mid + 1
        else:
            hi = mid - 1
    return hi


print(int_sqrt(8))   # 2
print(int_sqrt(16))  # 4
```

</details>

<details>

<summary>[FACEBOOK] First Recurring Character in a String</summary>

Given a string `s`, return the first character whose **second occurrence** appears earliest as you scan left to right, or `None` if all characters are unique. For example, `"pythoninterviewquestion"` returns `"n"`.

**Answer**

Scan left to right while tracking seen characters in a `set`. The very first character already in `seen` is the first recurring character! This runs in **$$O(n)$$ time** and **$$O(\min(n, |\Sigma|))$$ space** (where $$|\Sigma|$$ is alphabet size).

```python
def first_recurring_char(s: str) -> str | None:
    """Return the first character to appear a second time, or None."""
    seen: set[str] = set()
    for ch in s:
        if ch in seen:
            return ch
        seen.add(ch)
    return None


print(first_recurring_char("pythoninterviewquestion"))  # "n"
print(first_recurring_char("abcdef"))                   # None
```

</details>

---

## Related Chapters

* [Python Data Manipulation](data-manipulation.md)
* [Data Structures & Algorithms](data-structures-and-algorithms.md)
* [Python Theoretical Questions](theoretical.md)
