Starting from your classroom, click on the green Create assignment button.

## Assignment Basics

![image](https://github.com/user-attachments/assets/07f5c8ee-a959-4003-9736-251079411081)

**Assignment Title**

This is the name students will see when they accept the assignment. It has to be unique to your classroom and is used to create the prefix to the student repositories that are created. You can change the prefix if you want.

I go with something like `01: Hello World` which gets the prefix `01-hello-world`. 

> [!WARNING]
> Something we discovered last year is that repository slugs are limited to 100 characters. When you create a new assignment GitHub will create a starter using the classroom name plus the repository slug. For example, the starter for Hello World is `kvs-cs-apa-2024-2025-01-hello-world-starter-01-hello-world`. That's the classroom name _KVS CS-APA 2024-2025_, the assignment name _01-hello-world_ and the template name _starter-01-hello-world_. Pretty easy to get up to 100 characters. The student repositories will just be the assignment name plus their username like `01-hello-world-bob-github`. 

**Deadline**

If you want late submissions flagged you can set a due date. The date and time you set will be in whatever timezone you're in, but when it's displayed in GitHub it's shown in GMT which can confuse students.

You also have the option to make it a cutoff date which will lock submissions after the due date and students can't submit.

![image](https://github.com/user-attachments/assets/92d8493c-88e3-4f79-bb4e-3892a3215949)

**Individual / Group**

You can create group assignments where multiple students have access to the same repository, but I've found it's kind of messy. The first person in each group has to create a group and then the others join that group. Not sure I'd try it in an intro class, but it's worked relatively well in CSIS. 

![image](https://github.com/user-attachments/assets/90f15fad-37ed-47b0-aa5f-592f458fd314)

## Starter code and IDE

![image](https://github.com/user-attachments/assets/de32b27a-e010-4875-810d-f7943ed00869)

**Add starter code**

If you're using a starter code repository this is where you select it. The search will query any repository you have access to. I usually just copy and paste it from the source repository so I don't have to keep searching.

**Visibility**

Always private. Otherwise everybody in the world could find their repository. If it's private it'll only be accessible to them and any teachers in your organization.

You can also grant them admin access to the repo. I never do, but there may be some cases with your advanced classes where that could be useful.

**IDE**

![image](https://github.com/user-attachments/assets/a78fcc66-d486-412a-98a4-078ccc26ccfc)

You can select a default editor for your students here. Options are MS MakeCode (yeah, no clue) or VS Code. Plus, if you've enabled Codespaces in your org it will appear here. 

It really doesn't matter what you pick here, although I use Codespaces for APA. Even if you don't select Codespaces, if you have it enabled in your org they'll still be able to open the lab in Codespaces from GitHub. And since it's just a git repo, any IDE that understands git can clone the repo.

## Autograding and feedback

![image](https://github.com/user-attachments/assets/83851cd8-ba87-4163-930a-77accc495fe3)

**Autograding tests**

If you want to use the built in autograding, you can set it up here. I don't. And we'll talk about that later.  

**Protected Paths**

This is where you set file paths that will flag submissions for file changes. 

You always want to include `.github/**/*` which will flag any file in any folder under the `.github` folder in their repository. There's nothing in there that they should be changing. 

For JUnit labs I name my test classes starting with `Test_` so I also add `Test_*.java` to the list. 

> [!NOTE]
> This doesn't stop them from being able to see or edit those files, but it will put a flag on the roster when it happens. 

**Enable Feedback**

I always check this. It makes it easier to see what students do between submissions. 

## Linking Students

Once created, you'll have a link on top of the page. Copy and paste that for your students. When they follow it the starter code will copy to a new repository for them to work from.

![image](https://github.com/user-attachments/assets/83e3ca7d-2165-4702-9c9e-41fb26983e5e)

## Repository spaghetti

Each assignment will have a starter repository even if you don't use your own. It'll be named based on the course name and assignment name. If you use a starter, that's another repository. Plus, each student will have their own repository. 

This is sort of what it looks like with the Hello World repo with a class of just 3 students. 

```mermaid
graph TB
    start[starter-01-hello-world]
    course[kvs-cs-apa-2024-2025-01-hello-world-starter-01-hello-world]
    s1[01-hello-world-bob]
    s2[01-hello-world-susan]
    s3[01-hello-world-ralph]
    start --> course
    course --> s1
    course --> s2
    course --> s3
```

**Why this matters**

Bob found a bug in the lab. Maybe it's a typo in the instructions. Maybe it's an issue with the unit test file. Hah, like that ever happens 🤣 If you fix the issue in `starter-01-hello-world` nobody in the class will ever get the updated version.

If you fix it in `kvs-cs-apa-2024-2025-01-hello-world-starter-01-hello-world` then any student that hasn't accepted the assignment yet will get the updated version. Anyone that's already accepted it will also get a notification in their repository that they can pull the update, or you can do it for them. I have found that pulling updates isn't always as neat and clean as it should be though. 

Plus, you still need to fix it in `starter-01-hello-world` so that it's fixed for next year. 

> [!NOTE]
> If your update to an existing student repo includes changes to protected files they'll be flagged even if it's you doing the update.