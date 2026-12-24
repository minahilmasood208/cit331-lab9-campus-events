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




Task 3: List
Filter Results
Based on the provided events.json seed data, the expected results are:
Address	Events shown
category=Workshop	2
when=upcoming	4
when=past	2
q=lab	3
category=Talk&when=past	0
Note: The upcoming and past counts depend on the current date. These results assume the lab's original date conditions.
1. What does use ($category, $when, $q, $today) do in the filter function?
Ans: It allows the anonymous function to access the variables defined outside the function. These variables are used to filter events according to category, time, search query and today's date.


2. Why is the date compared as a string ("2027-01-12" < "2027-02-01") and why does this work?
Ans: The dates are stored in YYYY-MM-DD format. Since the year, month and day are arranged in order, PHP can compare them as strings correctly.


3. Why are the flash messages looked up in an array instead of printed?
Ans: Flash messages are looked up in an array to allow only predefined and approved messages. This prevents unsafe user input from being printed directly and helps protect against XSS attacks.
4. Which array functions calculate the statistics?
Ans:
- count() – Calculates the total number of events, upcoming events and categories.
- array_filter() – Filters upcoming events.
- array_column() – Extracts seats and categories from event records.
- array_sum() – Calculates the total number of seats.
- array_count_values() – Counts the occurrences of each category.
All statistics are calculated using all events, not just the filtered events.


Task 4: Add
1. What is Post-Redirect-Get and which problem does it solve?
Post-Redirect-Get (PRG) is a design pattern in which the server redirects the user to a GET page after a successful POST request. It prevents duplicate form submissions when the user refreshes the page.
2. Which function validated the seats? What does it return for "ten"?
The filter_var() function with FILTER_VALIDATE_INT validates the seats. It returns false for "ten" because it is not a valid integer.
3. How is the date validated (two checks)?
- It checks whether the date is a real date in YYYY-MM-DD format.
- It checks whether the date is today or in the future, not in the past.
4. What was the message when I changed the category value in DevTools?
The message displayed was:

"Choose a category from the list."
This happens because the changed value is not in the CATEGORIES whitelist.
5. Where should text be escaped: when it is saved or when it is printed? Why?
Text should be escaped when it is printed. This keeps the original data unchanged in the JSON file while preventing malicious HTML or scripts from executing in the browser.



## Task 5: delete and export

| Address | Status | What the page shows |
|---|---|---|
| events.php | 200 | Events list with filters and statistics. |
| delete.php (typed in the address bar) | 405 | 405 Method Not Allowed: use the Delete button on the events page. |
| nonexistent.php | 404 | Not Found error. |
| data/events.json | 200 | JSON data containing the stored events. |
| export.php | 200 | Downloads the events as a CSV file. |

**1. Why must delete use POST?**

Delete must use POST because it changes stored data. Using GET could cause accidental deletion when browsers or search engines open a link.

**2. What do the two headers in export.php do?**

- `Content-Type` tells the browser that the response is a CSV file.
- `Content-Disposition` tells the browser to download the file with the specified filename.

**3. Why does delete.php use basename() before unlink()?**

It removes directory paths from the filename so that only the intended poster file inside the uploads folder is deleted.

**4. What does fputcsv do for a value that contains a comma?**

It automatically encloses the value in double quotes so that the comma is treated as part of the value instead of a column separator.



## Task 6: upload

| Test | Result |
|---|---|
| Normal PNG | Accepted successfully. Thumbnail appears in the events list. |
| File over 1 MB | Rejected with a file size error. |
| fake.jpg (really text) | Rejected because it is not a real image. |
| shell.png (really PHP) | Rejected because it is not a valid image. |

**1. Why is the real type checked with finfo and not with the file name or the browser's type?**

Because file names and browser types can be changed easily. `finfo` checks the actual content of the file to identify its real type.

**2. Why does the file get a random name?**

A random name prevents duplicate filenames, accidental overwriting and unsafe filenames.

**3. What does .htaccess in uploads protect against?**

It prevents PHP scripts from running inside the uploads folder and disables directory listing.

**4. Which PHP settings limit upload size?**

The two main settings in `php.ini` are:

- `upload_max_filesize`: Limits the maximum size of an uploaded file.
- `post_max_size`: Limits the total size of a POST request.