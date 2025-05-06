We're CS nerds. We can make this better.

I forked the 3 main grading scripts; input / output, Java, and reporting; to make this work. The downside is you can no longer use the built in fields to create tests when you make an assignment. You'll have to create a YAML file in the source repository that's then copied along to the students' repositories. The advantage to that is you don't have to worry about creating tests more than once after the first year. 

> [!NOTE]
> I'm using the workflow file in the [Java Codespaces template](https://github.com/KatyISD/template-java-codespaces) from earlier as an example. You can see the whole file there. But, if you're using that template to shell your labs then most of what's below you won't need to worry about. 

## YAML?

A YAML file is a text file, similar in function to JSON, that uses indention to organize parts. 

## Workflows

GitHub Actions call it a workflow file when you put a yaml file in a specific folder. In our case we're going to use `.github/workflows/classroom.yml`. 

We're going to look at the 4 parts of the `classroom.yml` file in pieces so we don't get overwhelmed.

#### Name

```yml
name: Autograding Tests
```

Easiest part first. Each workflow needs a name that shows up under the Actions tab on a repository. Students won't usually see this, but it does help when you go digging. I never change the name.

#### On

```yaml
on:
  push:
    branches:
      - "main"
      - "master"
  repository_dispatch:
``` 

This tells GitHub when to run the workflow. In this example it'll run any time something is pushed to either the `main` or `master` branch or when you run it manually. 

## Permissions

```yaml
permissions:
  checks: write
  actions: read
  contents: write
  issues: write
  pull-requests: write
```