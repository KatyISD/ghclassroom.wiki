# About GitHub Classroom

## What is git?

* Version control system
* Free & Open Source
* Distributed

### Git Flow

A git repository is made up of branches, commits, and tags. You can check out from a branch, work on your code and commit back to that branch. When you're ready you can merge the branch you're working on back to the main branch, usually called either `main` or `master`. 

For those that like pictures, here ya go. 

![image](https://github.com/user-attachments/assets/61081f4a-ff1f-4005-bbf9-f1b1b415ceef)

This repository has a `master` branch. A bug was discovered and was fixed in a branch called `bugfix` which was then merged back into `master` once fixed. Another branch, `feature`, was used to add a new feature and then merged back into `master`. 

## What is GitHub?

* Website built on top of a git server
* Adds issue tracking, sharing, and other fun stuff
* Bought by Microsoft in Oct 2018 for $7.5b

## What is GitHub Classroom?

* Website that sits on top of GitHub for teachers and students
* Create and distribute assignments
* Provide feedback
* Download student repositories
* Automated testing
  * Output matching and unit tests
  * Multiple tests

### Snags

**Everybody needs a GitHub account**

Have students use their phones on data or create accounts at home. GH tends to shut down connections if too many people register from the same IP at the same time.

**District GitHub blocks**

Students in any of the computer science courses are automatically added to a whitelist that is allowed to use GitHub from school networks. All other students are blocked. 

Teachers are not blocked.

Everybody is used when using their own device on the public Wi-Fi.

**No student groups**

What I do is add a suffix to student names like `- p2` for second period so I can filter just that class.

**Students and test cases**

Unit test files are usually part of the repository so students will be able to see them. You can add files to the repository later and it will regrade if that's an issue.

Students can also edit any files in the repository, including test files. There is a way to flag them as protected so you'll know when it happens. 

**Doesn't link to Canvas**

Haven't figured a way around this yet. 
