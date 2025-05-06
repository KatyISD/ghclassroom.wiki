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

## Checking out assignments

When a student goes to their repository they can click on the Green code button to open their Codespace for the lab. 

![image](https://github.com/user-attachments/assets/139649a8-dc05-4b84-87e0-740e914d5248)

The first time the Codespace will take a bit to spin up, but subsequent loads will be faster as long as the Codespace is just asleep. 

## Turning in work

When students are ready to turn in a lab they click on the Git tab on the left side. It looks like an upside down flowchart. They'll enter a message, and they have to enter a message. And then click the arrow to the right of commit and select commit and sync. That will commit their code and then push it back to their GitHub repository.

![image](https://github.com/user-attachments/assets/d2117751-26b6-4319-959c-2d80fb0468fb)

If you've set up autograding then it'll take over after their code is pushed and grade their submission. 

## Customizing Codespaces

To customize a dev container you'll edit the `.devcontainer/devcontainer.json` file in your starter repository. Students will get this file in their repo and then have those settings applied. 

This is the `devcontainer.json` file that we started with that loads the default Microsoft container with Java 21.

```json
{
	"name": "Java",
	"image": "mcr.microsoft.com/devcontainers/java:1-21-bullseye",
	"features": {
		"ghcr.io/devcontainers/features/java:1": {
			"version": "none",
			"installMaven": "false",
			"installGradle": "false"
		}
	},
	"customizations": {
		"vscode": {
			// Add the IDs of extensions you want installed when the container is created.
			"extensions": [
				"streetsidesoftware.code-spell-checker",
				"vscjava.vscode-java-pack"
			]
		}
	}
}
```

Two things we added were the extensions for VSCode. The VSCode Java pack has to be there to make it easier to compile and run Java. And I added a spell checker so I didn't have to read through students' guesses of how a word is supposed to be spelled.

The problem is the default image is huge. About 2gb. We had students that weren't closing out Codespaces when they finished a lab and by the end of the month they'd used up their quotas. So I built my own [lightweight image](https://github.com/KatyISD/codespaces-java) and cut that down to about 500mb and we haven't hit that limit since. Our `devcontainer.json` file looks like this now.

```json
{
	"name": "Java",
	"image": "ghcr.io/katyisd/codespaces-java:main",
	"features": {
	},
	"customizations": {
		"vscode": {
			// Add the IDs of extensions you want installed when the container is created.
			"extensions": [
				"streetsidesoftware.code-spell-checker",
				"vscjava.vscode-java-pack"
			]
		}
	}
}
```

No feature options, same VSCode extensions, and linking to the smaller image. 

If you're teaching something other than Java you can customize this as much as you want. For example, in my Cloud class we did a lab where students had to import data from a CSV file into a PostgreSQL database. I was able to create a `Dockerfile` and `docker-compose.yml` file to load all the services I needed and students had the tools they needed when they started their Codespace. Great for one-off labs where you don't want to install software in the entire lab or when you're using something that you aren't able to install. 