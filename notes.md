# Lab 9 notes
 
## Task 1: arrays
1. What does unset() leave behind in the keys of an indexed array? 

Ans: The unset() function removes an element but does not renumber the remaining keys. It leaves gaps in the array indexes. Use array_values() to reindex the array


2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list? 
Ans:array_filter() preserves the original keys of matching elements. In this example, the matching records have keys 2, 3, and 4. Use array_values() to create a fresh list starting from index 0.
$big = array_values($big);


3. What is the PHP equivalent of JavaScript's map, filter and reduce? 
Ans:- map() → array_map()
- filter() → array_filter()
- reduce() → array_reduce()
These PHP functions perform similar operations but take the array as an argument.


4. What does usort need as its second argument, and what does <=> return? 
Ans:usort() needs a comparison function as its second argument. The spaceship operator (<=>) returns:
- -1 if the left value is smaller.
- 0 if both values are equal.
- 1 if the left value is greater.


5. Why is an array of records the same shape as JSON? 
Ans:An array of records contains a list of associative arrays, where each record has keys and values. When JSON is decoded using json_decode($json, true), JSON objects become associative arrays, giving the same structure.
