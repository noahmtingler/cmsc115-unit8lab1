# Lab Reflection: Unit 8 Lab 1 - Git Version Control + Debugging (BuggyProgram)

## Student Name
Noah Tingler

## GitHub Repository URL
https://github.com/noahmtingler/cmsc115-unit8lab1

---

# Commit 1: Initial Commit

## What did you include in this commit?
- I included the original BuggyProgram.java file, all three JUnit test classes, the README.md file, reflection.md, pom.xml, and the .gitignore file.
-

## What was the purpose of this commit?

- The purpose of this commit was to establish a baseline of the original project before making any changes. This allows me to reference the original code and track individual changes throughout the debugging process.


---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
- Both testGrades() and testEdges() were failing before I corrected the method.

## What was the issue in the code?
- The return values for "Exceeds" and "Meets" were reversed. Additionally, the conditional statements used greater-than operators instead of greater-than-or-equal-to operators, causing boundary scores of 90 and 80 to be classified incorrectly.

## What change did you make to fix it?
- I corrected the return values and changed both comparison operators from > to >=. This ensured that scores of 90 and above returned "Exceeds," scores between 80 and 89 returned "Meets," and scores below 80 returned "Does Not Meet."

## How did the tests help guide your fix?
- The JUnit tests allowed me to compare the expected results against the actual results returned by the method. The boundary tests helped me identify the incorrect comparison operators. After making my corrections, I ran Task1Test again and verified that both tests passed.

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
- All three tests were failing: testEmpty(), testOddNumbers(), and testSumEvenNumbers().

## What was the issue in the code?
-The sum variable was initialized to 1 instead of 0. Additionally, the loop used <= instead of <, causing an ArrayIndexOutOfBoundsException when attempting to access an invalid array index.


## What change did you make to fix it?
-I changed the initial value of sum from 1 to 0 and changed the loop condition from i <= values.length to i < values.length. This prevented the loop from accessing an invalid index and ensured the correct sum was calculated.

## How did the tests help guide your fix?
-The JUnit tests identified the array indexing issue by displaying an ArrayIndexOutOfBoundsException. After correcting the loop condition and the initial sum value, I ran Task2Test again and verified that all three tests passed.

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
- The testSumRangeReverseOrder() test was failing. The other two tests passed.

## What was the issue in the code?
- The loop assumed that the starting value was always less than or equal to the ending value. When the values were provided in reverse order, the loop did not execute and returned 0 instead of the expected sum.

## What change did you make to fix it?
- I added an if statement that checks whether start is greater than end. If it is, I use a temporary variable to swap the two values before executing the loop.


## How did the tests help guide your fix?
- The JUnit tests helped me identify that the method did not correctly handle values provided in reverse order. After adding the conditional statement, I ran Task3Test again and verified that all three tests passed.

---

# Overall Reflection

## Which task was the easiest to fix? Why?
- Task 1 was the easiest to fix because the issue was related to incorrect conditional statements and comparison operators. Once I identified the expected grading boundaries, the corrections were straightforward.


## Which task was the most difficult? Why?
- Task 2 was the most difficult because it contained two separate issues. I had to correct both the array indexing condition and the initial value of the sum variable to ensure the method returned the correct results.

## How did Git help you track your progress through the debugging process?
- Git allowed me to track each correction individually through separate commits. I was able to review the changes made to each method and maintain a history of my progress throughout the assignment.

## Why is it important to make small, frequent commits when debugging code?
- Making small, frequent commits makes it easier to identify which changes corrected a specific issue. It also allows developers to revert individual changes if a correction introduces another problem.


## What did you learn about using JUnit tests to guide debugging?
- I learned that JUnit tests are useful for identifying specific problems within individual methods. Comparing expected and actual results helped me understand why the code was failing and verify that my corrections resolved the issues without affecting other functionality.


---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
- I completed my overall reflection, documented the debugging process, and verified that all eight JUnit tests passed across the three tasks.

## Why is it useful to document your work after completing a programming task?
- Documenting completed work provides a record of the problems encountered, the corrections made, and the reasoning behind those corrections. This makes it easier for other developers to understand the changes and maintain the program in the future.