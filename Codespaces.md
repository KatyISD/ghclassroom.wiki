Codespaces is an online version of VSCode that runs through a web browser, including on Chromebooks. There's nothing to install in the lab, but you can customize the container depending on what you need. Or, you can just use the default. It probably has what you need.

## Launching Codespaces

If your organization has Codespaces enabled students can launch Codespaces by clicking on the green Code button in their repository and selecting Codespaces. It takes a bit for the container to launch and clone their repository, but once it's there they shouldn't see any difference compared to running VSCode locally on their computer. 

## Codespaces Settings

This is possibly the most important section on this page. Students get free access to Codespaces, but it's not unlimited. My suggestion is for students to go to their [Codespaces settings](https://github.com/settings/codespaces) and make sure the default timeout and retention periods are reasonable. 

![image](https://github.com/user-attachments/assets/ae090377-1d31-436a-b8a0-bf42fec674d7)

Timeout is how long a container will stay running before it goes to sleep. A sleeping container can wake back up with the same code, but the time asleep won't count towards the student's limits. Currently they get 120 "core hours" free per month, and the default machine is 2 cores so they'll have 60 hours of usage each month. We've never hit this limit in KVS. 

Retention is how many days the container will stay asleep before it's reclaimed. When it's reclaimed the student's code goes away unless they've committed it back to their repository. Students get 20 GB a month storage. With multiple containers online at the same time it's possible to go over this limit. We did in KVS until we switched from the default container which is about 2gb to a [very light container](https://github.com/KatyISD/codespaces-java) that's about 500 megs. 

Students can also [view their Codespaces](https://github.com/codespaces) online and remove the one's they're finished with. Or, let the retention periods expire and GitHub will take care of it for them. If a Codespace is deleted students can reopen them from their repository. 

> [!CAUTION]
> Code isn't 100% safe until it's committed and pushed back to their repository. If the code is only in a Codespace and that Codespace gets reclaimed the student will lose their code. 