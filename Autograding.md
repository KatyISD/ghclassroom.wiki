Assignments can be setup to automatically grade when their pushed back to the repository. 

## Default Autograding

![image](https://github.com/user-attachments/assets/0ca7c6cc-061d-4574-a3d5-704ce4b14440)

When you create an assignment there are fields to add autograding tests. I'm not a fan of these and do it a little differently, shown below. But the built in options are the quickest and easiest. 

Adding a test you have options for input/output, Java, or any custom command. 

![image](https://github.com/user-attachments/assets/cc5061c7-6c6a-46de-b9b8-d182684757c2)

### Input / Output

![image](https://github.com/user-attachments/assets/b442bef7-2d5d-404e-b5d5-a910958942ae)

**Test Name**

This will show up for both you and students and lets you identify the test.

**Setup Command**

Optional command to run prior to grading. For a Java assignment this will be the command to compile `.java` files.

**Run Command**

Command to execute the test.

**Inputs**

Anything in this field will be part of `stdin` when the submitted program runs. Optional.

**Expected Output**

What the code should output. Compared to `stdout` to determine if it's correct.

**Comparison Method**

| Method | |
| --- | --- |
| Included | The expected output is somewhere in the actual output. |
| Exact | The expected output must match the actual output character by character. A trailing space or blank line at the end will cause it to fail. |
| Regex | Regular expression match |

**Points & Timeout**

Number of points assigned to this test. I usually set it up so that all tests combined add up to 100 points.

Timeout is the number of minutes that the code is allowed to run before it is considered a failure. 

### Java Tests

![image](https://github.com/user-attachments/assets/465df2d7-facd-4253-a1d6-460c716a3110)

All of the fields are the same as the input / output test. The difference is that instead of comparing code it will use the exit code of the run command to determine pass or fail. A 0 is a pass, anything else is a fail. JUnit uses this and will exit with a 0 if all tests pass and a 1 if any tests fail.

## Why not use the built in tests?

