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

There's also a run command test type where you can run any command. It uses the same exit code method to determine pass or fail. 

## Why not use the built in tests?

#### Exact is too exact

This is what triggered me to start writing my own grading scripts. First unit and students were supposed to print out the adorable fish below. 

```
     ________
|\  /      " \
| \/          \
| /\    )) \__/
|/  \________/
```

Some students didn't put enough spaces inside the fish. Some used a ° instead of ". Some had a trailing space on each line. All of those would cause the exact input / output grader to fail the submission. Especially early in the year that's just too much frustration for somebody starting out. 

What I did was fork the I/O grader and added a `loose` option to give you more options on how the output is compared. The [repository for my forked grader](https://github.com/CompSciRocks/autograding-io-grader) has more info about using the loose comparison type. 

#### Student feedback

This is close to the default feedback that a student will see on a unit tested assignment. It's just the stack trace. For somebody new to coding it's overwhelming. 

![image](https://github.com/user-attachments/assets/1107a6ed-ce25-45a5-b1e7-db10999ee629)

Enabling feedback when you create an assignment does open up a pull request where you can leave individual feedback. That helps, but only a bit. 

#### Partial credit

Depending on the grader, sometimes you want to give partial credit. The built in graders don't allow this. They're all or nothing. 

If you're running a test class with 10 assertations and want each to be worth 10%, that's not an option. 

#### Test all the things

Want to run student's code through a linter and take off for capitalizing variable names or not indenting correctly? You can do that with a custom script. The test scripts I've written don't do this, but since a script is just a Python or JavaScript file you can have it do anything you want. 

## Custom Scripts

Since Classroom grades through [Actions](https://github.com/features/actions) and CI/CD you can customize it however you want. Just, not through the main interface. By editing a yaml file you can run existing actions or write you're own. 

This page is already getting pretty long, so we'll talk about how you make this work on the next page. For now let's just look at the options that have been added. 

#### Loose comparisons

Brushed on this one above. I've added a `loose` comparison type for input / output tests. Now you can ignore blank lines. Trim white space from the ends of lines, or just the right or left edge. Or, like on the fish, compress multiple spaces down to one before comparing. 

#### Improved feedback

This was the big one. The grading and reporting scripts now create issues in the student repository that's easier to follow. Instead of the stack trace screenshot above students will see something like this. It's also emailed to them unless they've turned off notifications. 

![image](https://github.com/user-attachments/assets/4c454d1d-0cbb-449f-95c4-12d9605c12a6)

Input / output tests show like this to make it easier to see your mistakes.

![image](https://github.com/user-attachments/assets/f2ec2582-af73-4bb8-9981-f376c848969b)

#### Partial Credit

This is only setup on the unit test action, but you can now optionally grade with partial credit where each test is worth a percentage of the point total. 

