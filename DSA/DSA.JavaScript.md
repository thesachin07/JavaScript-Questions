# JavaScipt DSA Problems

### Two Sum Problem

1. You are given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.
You may assume that each input would have exactly one solution, and you may not use the same element twice.
You can return the answer in any order.

Brute Force Approach :
 ```
 var twoSum = function(nums, target) {
 
    for(let i=0; i<nums.length; i++){
       for(let j =i+1; j>0; j--){
        if (nums[i] + nums[j] == target){
            return [i, j]
        }
       }
    }
};
```
Hash Map Approach(optimized)
```
var twoSum = function(nums, target){
    let map = new Map()
    for(let i =0; i<nums.length; i++){
        let diff = target - nums[i]
        if( map.has(diff)){
            return [map.get(diff), i]
        }
        map.set(nums[i], i)
    }
}
```
### Duplicate Problem

2. Given an integer array nums, return true if any value appears at least twice in the array, and return false if every element is distinct.

Brute Force Approach
```
 var containsDuplicate = function(nums){
    for(let i =0; i<nums.length; i++){
        for(let j = i+1; j<nums.length; j++){
if (nums[i] == nums[j]){
    return true;
}
        }
    }
    return false
 }
 ```

 Optimized Approach using Set() method
```
 var containsDuplicate = function(nums) {
     const seen = new Set();
    
     for (let i =0; i<nums.length; i++) {
         if (seen.has(nums[i])) {
             return true;
         }
         seen.add(nums[i]);
     }
    
     return false;
 };
```
 Short One line Method
```
var containsDuplicate = function(nums) {
    return new Set(nums).size !== nums.length;
}; 
```

### Valid Anagram
3. Given two strings s and t, return true if t is an anagram of s, and false otherwise.

Normal Method of string to array conversion -> sort -> check both are equal or not:
```
var isAnagram = function(s, t) {
 if(s.length !== t.length)
 return false;
 let sortS =  s.split('').sort().join('')
 let sortT =  t.split('').sort().join('')

  return sortS === sortT
}
  ```

Hash Map (frequency counter) Approach with O(N) time complexity

```
var isAnagram = function(s, t) {
 if(s.length !== t.length)
 return false;

const count = {}
for(let char of s){
    if(count[char]){    
        count[char] += 1;
    }else {
        count[char] = 1
    }
}

for(let char of t){
    if(!count[char]){
      return false
    }
        count[char] -= 1
    }
    return true
}
```

Hash Map (frequency counter) Approach with O(N) time complexity ( One line writing way)
```
var isAnagram = function(s, t) {
    if (s.length !== t.length) return false;

    const count = {};

    // String 's' ke characters ki frequency count karo
    for (let char of s) {
        count[char] = (count[char] || 0) + 1;
    }

    // String 't' ke characters subtract karo
    for (let char of t) {
        if (!count[char]) {
            return false; // Character missing hai ya frequency zero ho chuki hai
        }
        count[char]--;
    }

    return true;
};
```

### Product of Array Except Self

4. Given an integer array nums, return an array answer such that answer[i] is equal to the product of all the elements of nums except nums[i].

The product of any prefix or suffix of nums is guaranteed to fit in a 32-bit integer.

You must write an algorithm that runs in O(n) time and without using the division operation.

```
var productExceptSelf = function(nums) {
    const n = nums.length;
    const result = new Array(n);
    
 
    let leftProduct = 1;
    for (let i = 0; i < n; i++) {
        result[i] = leftProduct;
        leftProduct *= nums[i];
    }

    let rightProduct = 1;
    for (let i = n - 1; i >= 0; i--) {
        result[i] *= rightProduct;
        rightProduct *= nums[i];
    }
    
    return result;
};
```
###  Longest Consecutive Sequence
5. Given an unsorted array of integers nums, return the length of the longest consecutive elements sequence.
   You must write an algorithm that runs in O(n) time.

   Approach- 1:
```
     var longestConsecutive = function(nums) {
    if (nums.length === 0) return 0;

    nums.sort((a, b) => a - b);

    let maxLength = 1;
    let currentLength = 1;

    for (let i = 0; i < nums.length - 1; i++) {
        if (nums[i] === nums[i + 1]) {
            continue;
        }

        if (nums[i + 1] - nums[i] === 1) {
            currentLength++;
        } else {
            maxLength = Math.max(maxLength, currentLength);
            currentLength = 1;
        }
    }
    return Math.max(maxLength, currentLength) }
```
Approach - 2 :
```
var longestConsecutive = function(nums) {
    if (nums.length === 0) return 0;

    const numSet = new Set(nums);
    let maxLength = 0;

    for (let num of numSet) {

        if (!numSet.has(num - 1)) {
            let currentNum = num;
            let currentLength = 1;

            while (numSet.has(currentNum + 1)) {
                currentNum += 1;
                currentLength += 1;
            }

            maxLength = Math.max(maxLength, currentLength);
        }
    }

    return maxLength;
};
```
 6. Given an integer array arr and a mapping function fn, return a new array with a transformation applied to each element.
```
var map = function(arr, fn) {
    const res = [];
    for (let i = 0; i < arr.length; i++) {
        res.push(fn(arr[i], i));
    }
    return res;
};
```
Two Sum II - Input Array Is Sorted

7. You are given a 1-indexed array of integers numbers that is already sorted in non-decreasing order.
Find two numbers such that they add up to a specific target number. Let these two numbers be numbers[index1] and numbers[index2] where 1 <= index1 < index2 <= numbers.length.
Return the indices of the two numbers index1 and index2 as an integer array [index1, index2] of length 2.
The tests are generated such that there is exactly one solution. You may not use the same element twice.
Your solution must use only constant extra space.
 ```
var twoSum = function(numbers, target) {
    let left = 0;
    let right = numbers.length - 1;
    
    while (left < right) {
        let sum = numbers[left] + numbers[right];
        
        if (sum === target) {
            return [left + 1, right + 1];
        } else if (sum < target) {
            left++;
        } else {
            right--;
        }
    }
};
```
 Container With Most Water

 8. You are given an integer array height of length n. There are n vertical lines drawn such that the two endpoints of the ith line are (i, 0) and (i, height[i]).
Find two lines that together with the x-axis form a container, such that the container contains the most water.
Return the maximum amount of water a container can store.
Notice that you may not slant the container.

Brute Force Approach
```
function maxArea(arr){
   let width
   let maxWater = 0
   
    for(let i=0; i<arr.length; i++){
        for(let j = i+1; j<arr.length; j++){
            width = j-i
          let  height = Math.min(arr[i], arr[j])
            let area = width * height
           maxWater =  Math.max(maxWater, area)
        }
    }
return maxWater
}
```
Optimal Approach (Two Pointer)
```
function maxArea(height){
  let width = 0
  let maxWater = 0
  let left = 0
  let right = height.length-1
  while(left < right){
    width = right-left
    const h = Math.min(height[left], height[right])
    const area = width * h
    maxWater = Math.max(maxWater, area)

   height[left] < height[right]? left++ : right--
  }
  return maxWater
}
```
### Trapping Rain Water

9. Given n non-negative integers representing an elevation map where the width of each bar is 1, compute how much water it can trap after raining.

Brute force
```
var trap = function(height) {
    let water = 0;
    const n = height.length;

    for (let i = 0; i < n; i++) {
        let leftMax = 0, rightMax = 0;

        for (let j = 0; j <= i; j++) {
            leftMax = Math.max(leftMax, height[j]);
        }

        for (let j = i; j < n; j++) {
            rightMax = Math.max(rightMax, height[j]);
        }

        water += Math.min(leftMax, rightMax) - height[i];
    }

    return water;
};
```
Optimal Approach
```

var trap = function(height) {
    let left = 0, right = height.length - 1;
    let leftMax = 0, rightMax = 0;
    let water = 0;

    while (left < right) {
        if (height[left] < height[right]) {
            if (height[left] >= leftMax) {
                leftMax = height[left];
            } else {
                water += leftMax - height[left];
            }
            left++;
        } else {
            if (height[right] >= rightMax) {
                rightMax = height[right];
            } else {
                water += rightMax - height[right];
            }
            right--;
        }
    }

    return water;
};
```

### Reverse a words in a string
 9. Given an input string s, reverse the order of the words.
A word is defined as a sequence of non-space characters. The words in s will be separated by at least one space.
Return a string of the words in reverse order concatenated by a single space.
Note that s may contain leading or trailing spaces or multiple spaces between two words. The returned string should only have a single space separating the words. Do not include any extra spaces.
```
var reverseWords = function(s) {
   let result = s.trim().split(/\s+/).reverse().join(' ')
    return result;
};
```
### Move Zeroes
 10. Given an integer array nums, move all 0's to the end of it while maintaining the relative order of the non-zero elements.
Note that you must do this in-place without making a copy of the array.

Brute force Approach is:-
```
var moveZeroes = function(nums) {
    let temp = []
    for(let i =0; i<nums.length; i++){
        if(nums[i] !== 0 ){
            temp.push(nums[i])
        }
    }

    for(let i = 0; i<temp.length; i++){
        nums[i] = temp[i]
    }

    for(let i = temp.length; i<nums.length; i++){
        nums[i] = 0;
    }
};
```
Optimal Approach is:- 
```
var moveZeroes = function(nums) {
    let lastNonZeroFoundAt = 0;
  
    for (let i = 0; i < nums.length; i++) {
        if (nums[i] !== 0) {
            let temp = nums[lastNonZeroFoundAt];
            nums[lastNonZeroFoundAt] = nums[i];
            nums[i] = temp;
            
            lastNonZeroFoundAt++;
        }
    }
};
```
### Missing Number 
11. Given an array nums containing n distinct numbers in the range [0, n], return the only number in the range that is missing from the array.

Optimal Approach :-
```
var missingNumber = function(nums) {
    let n = nums.length;
    let expectedSum = (n * (n + 1)) / 2;
    let actualSum = nums.reduce((acc, curr) => acc + curr, 0);
    return expectedSum - actualSum;
};
```
###  Single Element in a Sorted Array
12. You are given a sorted array consisting of only integers where every element appears exactly twice, except for one element which appears exactly once.

Return the single element that appears only once.
```
var singleNonDuplicate = function(nums) {
    let left = 0;
    let right = nums.length - 1;

    while (left < right) {
        let mid = Math.floor((left + right) / 2);

        
        if (mid % 2 === 1) {
            mid--;
        }

       
        if (nums[mid] === nums[mid + 1]) {
            left = mid + 2;
        } else {
            
            right = mid;
        }
    }

    return nums[left];
};
```

### Subarray Sum Equals K
13. Given an array of integers nums and an integer k, return the total number of subarrays whose sum equals to k.
A subarray is a contiguous non-empty sequence of elements within an array.

Brute Force Approach
```
var subarraySum = function(nums, k) {
    let count = 0
    for(let i= 0; i<nums.length; i++){
        let sum = 0
        for(let j =i; j<nums.length; j++){
 sum += nums[j]
 if(sum === k) count++
        }
    }
 return count
};
```

Optimal Approach
```
var subarraySum = function(nums, k) {
    let count = 0;
    let currentSum = 0;
    const prefixMap = new Map();
   
    prefixMap.set(0, 1);
    
    for (let i = 0; i < nums.length; i++) {
        currentSum += nums[i];
     
        if (prefixMap.has(currentSum - k)) {
            count += prefixMap.get(currentSum - k);
        }
   
        prefixMap.set(currentSum, (prefixMap.get(currentSum) || 0) + 1);
    }
    
    return count;
};
```
### Check if All A's Appears Before All B's
14. Given a string s consisting of only the characters 'a' and 'b', return true if every 'a' appears before every 'b' in the string. Otherwise, return false.
```
var checkString = function(s) {
    return !s.includes("ba");
};
```
### First Missing Positive Number
15. Given an unsorted integer array nums. Return the smallest positive integer that is not present in nums.
You must implement an algorithm that runs in O(n) time and uses O(1) auxiliary space.

```
var firstMissingPositive = function(nums) {
    const n = nums.length;

  
    for (let i = 0; i < n; i++) {
        while (
            nums[i] > 0 &&
            nums[i] <= n &&
            nums[nums[i] - 1] !== nums[i]
        ) {
            const targetIdx = nums[i] - 1;
            [nums[i], nums[targetIdx]] = [nums[targetIdx], nums[i]];
        }
    }

    for (let i = 0; i < n; i++) {
        if (nums[i] !== i + 1) {
            return i + 1;
        }
    }

    return n + 1;
};
```
