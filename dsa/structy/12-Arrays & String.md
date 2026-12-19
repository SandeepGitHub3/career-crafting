# Arrays and Strings

- [Arrays and Strings](#arrays-and-strings)
  - [Intro](#intro)
  - [Problems](#problems)
    - [1. running sum](#1-running-sum)
    - [2. has subarray sum](#2-has-subarray-sum)
    - [3. sub array sum count](#3-subarray-sum-count)
    - [4. merge sort](#4-merge-sort)
    - [5. merge intervals](#5-merge-intervals)
    - [6. lexical order](#6-lexical-order)
    - [7. detect dictionary](#7-detect-dictionary)

    - [1. uncompress](#1-uncompress)
    - [2. five sort](#2-five-sort)


## Intro

Conatins Miscellaneous problems which do not fit is any other topic.Hence the problems may be unrelated to each other.

## Problems

### 1. running sum
Write a method, runningSum, that takes in a list of numbers. The method should return a new list of the same length where each element contains the running sum up to that index of the original list.

```
For example, the i-th result should be the sum of all elements 0 to i:

result[i] = numbers[0] + numbers[1] + numbers[2] + ... + numbers[i]
```

```
runningSum(List.of(4, 2, 1, 6, 3, 6)); // -> [ 4, 6, 7, 13, 16, 22 ] 
```

- This is an easy problem , but it introduces a very important concpet of **PREFIX SUM**
- Its called Prefix Sum as every element of the output is a sum of some prefix on input.

![alt text](https://github.com/SandeepGitHub3/career-crafting/releases/download/dsa-images/arrays-strings-image-15.png)

```
public static List<Integer> runningSum(List<Integer> numbers) {
    int total = 0;
    List<Integer> result = new ArrayList<>();
    for (int num : numbers) {
      total += num;
      result.add(total);
    }
    return result;
  }
```

```
n = length of array
Time: O(n)
Space: O(n)
```

### 2. has subarray sum
Take a list of numbers and a targetSum. The method should return a boolean indicating whether or not there exists a subarray of numbers that sums to the given target.

A subarray is a consecutive series of one or more elements of the list.

```
hasSubarraySum(List.of(1, 3, 1, 4, 3), 8); // -> true
```

#### 1. Brute Force Solution
Use Nested Loops. For each element check all the sub elements sum and verify if the sub element sum == target.
![alt text](https://github.com/SandeepGitHub3/career-crafting/releases/download/dsa-images/arrays-strings-image-16.png)
![alt text](https://github.com/SandeepGitHub3/career-crafting/releases/download/dsa-images/arrays-strings-image-17.png)

Time Complexity is O(n^3). Third n is becuase we need to loop once more to find the sum of elements in the loop.

#### 2. Use Prefix Sum
Prefix sum gives the sum of all elements for subarrays starting from  index 0. But it does not give the give the sum of elements from other indexes. For that we can subtract the subarray sum of the required index from the prefix sum to get the subarray sum from the required index.  

**NOTE** Do notice that we introduce the first element in the prefix sum array as 0.    

Time Complexity is O(n^2), since we still need to iterate through all elements to find this. 

![alt text](https://github.com/SandeepGitHub3/career-crafting/releases/download/dsa-images/arrays-strings-image-18.png)

To improve further, use a set of **previously seen prefix sums**. We do not need to store the prefix sum array separately. For each running sum `sum`, check whether `sum - targetSum` has been seen before. Starting the set with `0` allows subarrays beginning at index 0; checking before adding the current sum ensures the subarray is non-empty.

To improve further we can introduce a set. 
Since we now operate on the prefix array we are trying to find 2 pair of elements whose difference is equal to the target. This is more like the pair sum problem.

![alt text](https://github.com/SandeepGitHub3/career-crafting/releases/download/dsa-images/arrays-strings-image-19.png)

##### Original solution — Prefix sum array + HashSet

```
public static boolean hasSubarraySum(List<Integer> numbers, int targetSum) {
    List<Integer> prefixSum = new ArrayList<>();
    prefixSum.add(0);
    int currSum =0;
    for(int num: numbers){
      currSum = currSum + num;
      prefixSum.add(currSum);
    }

    Set<Integer> seen = new HashSet<>();
    for(int ps : prefixSum){
      int req = ps - targetSum;
      if (seen.contains(req)) return true;
      seen.add(ps);
    }
    return false;
  }
```

Time: O(n), Space: O(n).

#### 3. Running prefix sum + HashSet (single pass)

```java
public static boolean hasSubarraySum(List<Integer> numbers, int targetSum) {
    Set<Integer> prefixSums = new HashSet<>();
    prefixSums.add(0);

    int sum = 0;

    for (int num : numbers) {
        sum += num;

        if (prefixSums.contains(sum - targetSum)) {
            return true;
        }

        prefixSums.add(sum);
    }

    return false;
}
```

```
n = length of numbers
Time: O(n)
Space: O(n)
```
### 3. subarray sum count

Write a method, subarraySumCount, that takes in a list of numbers and a targetSum. The method should return the number of subarrays that sum to the given target.

A subarray is a consecutive series of one or more elements of the list.
--- 

```
subarraySumCount(
  List.of(-2, 1, 1, 1, -1, 1, 1, 1, 1), 
  3
); // -> 8
```
---
#### 1. Prefix sum array + HashMap (original solution)

- Difficult problem.
- Use prefix sum array 
- Somewhat similar to previous problem.
- Difference lies in using HashMap to keep track of the no of time we see the compliment and counter.

```
public static int subarraySumCount(List<Integer> numbers, int targetSum) {
    List<Integer> prefixSums = new ArrayList<>();
    prefixSums.add(0);
    int total = 0;
    for (int num : numbers) {
      total += num;
      prefixSums.add(total);
    }

    Map<Integer, Integer> seen = new HashMap<>();
    int count = 0;
    for (int current : prefixSums) {
      int complement = current - targetSum;
      if (seen.containsKey(complement)) {
        count += seen.get(complement);
      }
      if (!seen.containsKey(current)) {
        seen.put(current, 0);
      }
      seen.put(current, seen.get(current) + 1);
    }
    return count;
  }
```

#### 2. Running prefix sum + HashMap (single pass)

Similar to Has Subarray Sum, but we need to count **all** matching subarrays, not just check whether one exists.

- A HashSet tracks existence; a HashMap tracks the frequency of each prefix sum.
- If the current running sum is `sum`, the required previous prefix sum is `sum - targetSum`.
- Every occurrence of that previous prefix sum represents a different starting point for a valid subarray ending at the current index.

#### Intuition

Consider `numbers = [2, 3, -3, 4, 1]`, `targetSum = 5`.

```text
Numbers:           2   3  -3   4   1
Prefix sums:   0   2   5   2   6   7
                   ^       ^       ^
                   |       |       current sum
                   +-------+-- two occurrences of 2
```

At the last element, the running sum is 7. We need a previous prefix sum of 7 - 5 = 2.

```text
[ 2 | 3  -3   4   1 ]   -> 3 - 3 + 4 + 1 = 5
[ 2   3  -3 | 4   1 ]   ->         4 + 1 = 5
```

Both prefixes have sum 2, but they end at different indices. Removing either prefix leaves a different valid subarray.

A HashSet would count only one of these. A HashMap stores the frequency of 2 as 2, so we add 2 to the count.

The third valid subarray is `[2, 3]`, found earlier when the running sum was 5.

#### Solution

```java
public static int subarraySumCount(List<Integer> numbers, int targetSum) {
    Map<Integer, Integer> prefixSum = new HashMap<>();
    prefixSum.put(0, 1);

    int sum = 0;
    int count = 0;

    for (int num : numbers) {
        sum += num;

        count += prefixSum.getOrDefault(sum - targetSum, 0);

        prefixSum.put(sum, prefixSum.getOrDefault(sum, 0) + 1);
    }

    return count;
}
```

- Initialize `0 -> 1` to represent the empty prefix before index 0. This allows counting subarrays starting at index 0.
- Look up the required prefix sum and add its frequency to the count.
- Update the current prefix sum's frequency **after** counting, so we never count an empty subarray.

#### Dry run

Initially: map = `{0:1}`, count = 0.

| Number | Running sum | Required sum | New subarrays | Total count | Updated map |
| --- | --- | --- | --- | --- | --- |
| 2 | 2 | -3 | 0 | 0 | {0:1, 2:1} |
| 3 | 5 | 0 | 1 | 1 | {0:1, 2:1, 5:1} |
| -3 | 2 | -3 | 0 | 1 | {0:1, 2:2, 5:1} |
| 4 | 6 | 1 | 0 | 1 | {0:1, 2:2, 5:1, 6:1} |
| 1 | 7 | 2 | 2 | 3 | {0:1, 2:2, 5:1, 6:1, 7:1} |

Result: **3**.

#### Complexity

- Time: O(n) expected
- Space: O(n)

**Pattern to remember:** Has Subarray Sum uses a HashSet to check existence; Subarray Sum Count uses a HashMap to track frequency.

#### Prefix Sum — Patterns to Remember

> [!IMPORTANT]
> **Existence → HashSet. Frequency → HashMap.**

The first three problems introduce a common pattern:

| Problem | Data structure | Purpose |
| --- | --- | --- |
| Running Sum | List | Store cumulative sums |
| Has Subarray Sum | HashSet | Check whether a required previous prefix sum exists |
| Subarray Sum Count | HashMap | Count how many times a required previous prefix sum has occurred |

For both subarray sum problems:

```text
requiredPrefixSum = currentSum - targetSum
```

- **Existence:** `seen.contains(requiredPrefixSum)`
- **Frequency:** `count += seen.getOrDefault(requiredPrefixSum, 0)`
- Initialize the empty prefix with sum 0; check previous prefix sums before inserting the current one.

This pattern works even when the input contains negative numbers.

### 4. merge sort
return a new list containing elements of the original list sorted in ascending order using merge sort.

- Divide and Conqueur.   
Recursively Split the list into Halfs with Base case as a list with One elemement, since a list with one element is always sorted.
![alt text](https://github.com/SandeepGitHub3/career-crafting/releases/download/dsa-images/arrays-strings-image-20.png)

We then start merging the list. This is an important and core part of merge sort
![alt text](https://github.com/SandeepGitHub3/career-crafting/releases/download/dsa-images/arrays-strings-image-22.png)

![alt text](https://github.com/SandeepGitHub3/career-crafting/releases/download/dsa-images/arrays-strings-image-23.png)

Time complexity
![alt text](https://github.com/SandeepGitHub3/career-crafting/releases/download/dsa-images/arrays-strings-image-21.png)

#### Solution

Use inclusive start and end indexes to split the input without creating sublists. Recursively sort each half, then merge the two sorted lists using two pointers.

```java
public static List<Integer> mergeSort(List<Integer> nums) {
    return mergeSort(nums, 0, nums.size() - 1);
}

private static List<Integer> mergeSort(
        List<Integer> nums, int start, int end) {

    if (start > end) return new ArrayList<>();

    if (start == end) {
        List<Integer> sorted = new ArrayList<>();
        sorted.add(nums.get(start));
        return sorted;
    }

    int mid = start + (end - start) / 2;

    List<Integer> left = mergeSort(nums, start, mid);
    List<Integer> right = mergeSort(nums, mid + 1, end);

    return merge(left, right);
}

private static List<Integer> merge(
        List<Integer> left, List<Integer> right) {

    List<Integer> sorted = new ArrayList<>();

    int l = 0;
    int r = 0;

    while (l < left.size() && r < right.size()) {
        if (left.get(l) <= right.get(r)) {
            sorted.add(left.get(l));
            l++;
        } else {
            sorted.add(right.get(r));
            r++;
        }
    }

    while (l < left.size()) {
        sorted.add(left.get(l));
        l++;
    }

    while (r < right.size()) {
        sorted.add(right.get(r));
        r++;
    }

    return sorted;
}
```

- The base cases handle empty and single-element lists.
- Using `<=` preserves stability by choosing the left element first when values are equal.
- Explicit pointer increments and remainder loops keep the merge logic easy to follow.
- Peak auxiliary space is O(n), including the O(log n) recursion stack. Cumulative allocations are O(n log n), but intermediate lists need not remain live simultaneously.
- Time complexity assumes constant-time indexed access to the input list.

```
n = array size
Time: O(nlogn)
Space: O(n)
```

### 5. merge intervals 
[Leet Code](https://leetcode.com/problems/merge-intervals/description/)

Take in a list of intervals as an argument. Each interval is a list containing a pair of numbers representing a start and end time. Combine overlapping intervals and return a list containing the combined intervals.

```
List<List<Integer>> intervals = List.of(
  List.of(1, 4),
  List.of(12, 15),
  List.of(3, 7),
  List.of(8, 13)
);
Source.combineIntervals(intervals);
// -> [ [1, 7], [8, 15] ]
```

#### Approach
- Intervals will be combined based on where their start times are.If the start time of one interval is before the end time of another interval , they need to be combined.
- Sort the intervals, based on the start times.
- Traverse through the sorted intervals. 
- Maintain the first interval's start and end as the active interval.
- Compare the current interval's start with the active interval's end. If they overlap, extend the active end; otherwise, add the active interval to the result and start a new one.
- Add the final active interval after traversal.

![alt text](https://github.com/SandeepGitHub3/career-crafting/releases/download/dsa-images/arrays-strings-image-24.png)
---
![alt text](https://github.com/SandeepGitHub3/career-crafting/releases/download/dsa-images/arrays-strings-image-25.png)
---
![alt text](https://github.com/SandeepGitHub3/career-crafting/releases/download/dsa-images/arrays-strings-image-26.png)
---

#### Solution

Maintain the active interval using two variables, `start` and `end`. Finalize it when a non-overlapping interval is encountered, and add the last active interval after the loop.

```java
public static List<List<Integer>> combineIntervals(
        List<List<Integer>> intervals) {

    if (intervals.isEmpty()) return new ArrayList<>();

    List<List<Integer>> sortedIntervals = new ArrayList<>(intervals);
    Collections.sort(sortedIntervals,
        (l1, l2) -> Integer.compare(l1.get(0), l2.get(0)));

    List<List<Integer>> mergedIntervals = new ArrayList<>();

    int start = sortedIntervals.get(0).get(0);
    int end = sortedIntervals.get(0).get(1);

    for (int i = 1; i < sortedIntervals.size(); i++) {
        int currStart = sortedIntervals.get(i).get(0);
        int currEnd = sortedIntervals.get(i).get(1);

        if (currStart > end) {
            mergedIntervals.add(Arrays.asList(start, end));
            start = currStart;
            end = currEnd;
        } else {
            end = Math.max(end, currEnd);
        }
    }

    mergedIntervals.add(Arrays.asList(start, end));
    return mergedIntervals;
}
```

- Sorting by start time ensures that the active interval's start never needs to decrease.
- Copying the outer list avoids changing the original input order.
- Touching intervals are merged because a new interval is started only when `currStart > end`.

- If the input is an Array instead of List.
```
public int[][] merge(int[][] intervals) {
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));
        LinkedList<int[]> merged = new LinkedList<>();
        for (int[] interval : intervals) {
            // if the list of merged intervals is empty or if the current
            // interval does not overlap with the previous, simply append it.
            if (merged.isEmpty() || merged.getLast()[1] < interval[0]) {
                merged.add(interval);
            }
            // otherwise, there is overlap, so we merge the current and previous
            // intervals.
            else {
                merged.getLast()[1] = Math.max(
                    merged.getLast()[1],
                    interval[1]
                );
            }
        }
        return merged.toArray(new int[merged.size()][]);
    }
```
```
n = number of intervals
Time: O(nlogn)
Space: O(n)
```

### 6. lexical order
Write a method, lexicalOrder, that takes in 2 words and an alphabet string as an argument. The method should return true if the first word should appear before the second word if lexically-ordered according to the given alphabet order. If the second word should appear first, then return false.

Note that the alphabet string may be any arbitrary string.

Intuitively, Lexical Order is like "dictionary" order:

You can assume that all characters are lowercase a-z.

You can assume that the alphabet contains all 26 letters.

```
String alphabet = "abcdefghijklmnopqrstuvwxyz";
Source.lexicalOrder("apple", "dock", alphabet); // -> true
```

- The first character that differs between the 2 words determines the order.   
``` apple apply```
- Prefix corner cases: if all compared characters match, the shorter word comes first; identical words are also in order. The existing illustration represents a missing character as having the lowest rank.  
![alt text](https://github.com/SandeepGitHub3/career-crafting/releases/download/dsa-images/arrays-strings-image-27.png)
#### Solution

Use a HashMap to associate each character with its rank in the custom alphabet. Compare the words at matching indexes until the first differing character. If all compared characters match, compare the word lengths.

```java
public static boolean lexicalOrder(
        String word1, String word2, String alphabet) {

    Map<Character, Integer> alphabetOrder = new HashMap<>();

    for (int i = 0; i < alphabet.length(); i++) {
        alphabetOrder.put(alphabet.charAt(i), i);
    }

    int minLength = Math.min(word1.length(), word2.length());

    for (int i = 0; i < minLength; i++) {
        char c1 = word1.charAt(i);
        char c2 = word2.charAt(i);

        if (c1 != c2) {
            return alphabetOrder.get(c1) < alphabetOrder.get(c2);
        }
    }

    return word1.length() <= word2.length();
}
```

- The first differing character determines the order.
- A single index is sufficient because both words are traversed together.
- Primitive `char` comparisons avoid boxed reference comparisons.
- The rank map can be reused when comparing multiple words against the same alphabet.

```
a = length of alphabet
n = length of shorter word
Time: O(a + n)
Auxiliary space: O(a)
```

For the fixed 26-character alphabet, time is O(n + 1) and auxiliary space is O(1).

#### Alternative solution — indexOf (preferred for a single comparison)

Avoid constructing a rank map. Compare matching characters directly and look up their ranks using `alphabet.indexOf()` only when the first differing character is encountered.

```java
public static boolean lexicalOrder(
        String word1, String word2, String alphabet) {

    int minLength = Math.min(word1.length(), word2.length());

    for (int i = 0; i < minLength; i++) {
        char c1 = word1.charAt(i);
        char c2 = word2.charAt(i);

        if (c1 != c2) {
            return alphabet.indexOf(c1) < alphabet.indexOf(c2);
        }
    }

    return word1.length() <= word2.length();
}
```

- No preprocessing or additional data structure is required.
- `indexOf()` is called at most twice because the method returns immediately at the first mismatch.
- Explicit length comparison handles prefix cases without a sentinel character.
- A rank map remains useful when comparing multiple pairs against the same alphabet.

```
a = length of alphabet
n = length of shorter word
Time: O(a + n) worst case
Auxiliary space: O(1)
```

For a fixed 26-character alphabet, time is O(n + 1).

### 7. detect dictionary
Return a boolean indicating whether or not all words of the dictionary are lexically-ordered according to the alphabet.

You can assume that all characters are lowercase a-z.

You can assume that the alphabet contains all 26 letters.

```
List<String> dictionary = List.of("zoo", "tick", "tack", "door");
String alphabet = "ghzstijbacdopnfklmeqrxyuvw";
Source.detectDictionary(dictionary, alphabet); // -> true
```
--- 
Just an extension of the previous problem

```
public static boolean detectDictionary(List<String> dictionary, String alphabet) {
   
    for(int i=1;i<dictionary.size();i++){
      if(!isLexicalOrder(dictionary.get(i-1),dictionary.get(i),alphabet)) return false;
    }

    return true;
  }

  private static boolean isLexicalOrder(String word1, String word2, String alphabet){
    for(int i=0; i< Math.max(word1.length() ,word2.length()); i++){
      char c1 = i<word1.length() ? word1.charAt(i) :'\n';
      char c2 = i<word2.length() ? word2.charAt(i) :'\n';

      if(alphabet.indexOf(c1)<alphabet.indexOf(c2)) return true;
      if(alphabet.indexOf(c1)>alphabet.indexOf(c2)) return false;
    }

    return true;
  }
```

```
n = # of words in dictionary
k = # length of longest word
Time: O(nk)
Space: O(1)
```

//TODO check which chapter this should belong to
### 1. uncompress
return an uncompressed version of the string where each 'char' of a group is repeated 'number' times consecutively.

- Two Pointer  

```Source.uncompress("2c3a1t"); // -> "ccaaat"```

Use 2 pointers, to traverse the string and identify the numbers and characters

```
public static String uncompress(String s) {
    String result = "";
    String numbers = "0123456789";
    int i = 0;
    int j = 0;
    while (j < s.length()) {
      if (numbers.contains(String.valueOf(s.charAt(j)))) {
        j += 1;
      } else {
        int num = Integer.parseInt(s.substring(i, j));
        for (int count = 0; count < num; count += 1) {
          result += s.charAt(j);
        }
        j += 1;
        i = j;
      }
    }
    return result;
}
```


### 2. five sort
rearrange elements of the ArrayList such that all 5s appear at the end. Your method should perform this operation in-place by mutating the original ArrayList.

- Two Pointers

![Arrays-FiveSort.png](https://github.com/SandeepGitHub3/career-crafting/releases/download/dsa-images/arrays-strings-Arrays-FiveSort.png)
```
List<Integer> array = new ArrayList<>(List.of(12, 5, 1, 5, 12, 7));
Source.fiveSort(array);
// -> [12, 7, 1, 12, 5, 5] 
```

```
public static List<Integer> fiveSort(List<Integer> array) {
    int i = 0;
    int j = array.size() - 1;
    while (i < j) {
      if (array.get(j) == 5) {
        j -= 1;
      } else if (array.get(i) != 5) {
        i += 1;
      } else {
        Collections.swap(array, i, j);
      }
    }
    return array;
  }
```

Second solution, where both pointers start at end.

```
public static List<Integer> fiveSort(List<Integer> array) {
    int back = array.size()-1;
    int front = back;

    while(front >=0){
      if (array.get(front) == 5){
        int backElement = array.get(back);
        array.set(front,backElement);
        array.set(back,5);
        back--;
      }
      front--;
    }
    return array;
}
```
