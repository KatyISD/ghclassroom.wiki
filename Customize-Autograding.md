We're CS nerds. We can make this better.

I forked the 3 main grading scripts; input / output, Java, and reporting; to make this work. The downside is you can no longer use the built in fields to create tests when you make an assignment. You'll have to create a YAML file in the source repository that's then copied along to the students' repositories. The advantage to that is you don't have to worry about creating tests more than once after the first year. 

> [!NOTE]
> I'm using the workflow file in the [Java Codespaces template](https://github.com/KatyISD/template-java-codespaces) from earlier as an example. You can see the [whole file](https://github.com/KatyISD/template-java-codespaces/blob/main/.github/workflows/classroom.yml) there. But, if you're using that template to shell your labs then most of what's below you won't need to worry about. 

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

No need to change this either. 

## Permissions

```yaml
permissions:
  checks: write
  actions: read
  contents: write
  issues: write
  pull-requests: write
```

And, just leave this alone, too. It tells GitHub what the script has permission to do.

## Jobs

This is where we'll start tweaking a little. Actions can have multiple jobs, although this only has one. And each job can be multiple steps. 

```yaml
jobs:
  run-autograding-tests:
```

The first two lines tell the workflow that we're listing jobs and the first one is called `run-autograding-tests`. You can't change that name. It's important for all the individual steps to work together. 

#### Job settings

The next two lines tell what type of machine to run on an tell it not to run if `github-classroom[bot]` is the account that pushed. These are indented 2 spaces under the job id.

```yaml
    runs-on: ubuntu-latest
    if: github.actor != 'github-classroom[bot]`
```

#### Steps

There need to be at least 3 steps for this to work. The first checks out the code, any tests are run, and then the test results are reported. There may be more than 3 if you're running multiple tests. The template has 2 tests, so there are 4 steps.

##### Checkout

```yaml
   steps:
     - name: Checkout code
       uses: actions/checkout@v4
```

The first step just checks out the repository to a working folder on the container where the code will run. 

All of the following will be indented 2 spaces under the `steps:` element.

##### Unit Test

```yaml
- name: Test- Unit Test
  id: unit-test-example
  uses: compscirocks/autograding-junit4@main
  with: 
    test-name: Test - Unit Test
    test-class: Test_ClassName
    lib-path: ./.lib
    timeout: 5
    max-score: 50
```

| Field | |
| --- | --- |
| name | Name of the test. It's displayed both to teachers and students |
| id | Unique id for this test. Each test has to have one. I typically snake case these. |
| uses | The action to run. In this case it's running the main branch of the `compscirocks/autograding-junit4` action. |
| with | Heading for action settings |
| test-name | Another place for the name. I don't think it has to match the other name, but I usually set it that way. |
| test-class | The class where your JUnit 4 code lives. This will be built together with student code. |
| lib-path | Path, relative to the repository, where the JUnit and Hamcrest JAR files live. That folder is used as part of the classpath when the code is run so you can add additional JAR files. |
| timeout | Number of minutes before the code is considered a fail. If you need more accurate timing you can use the @timeout attribute on your unit test methods. |
| max-score | Max number of points for this individual test | 
| partial-credit | (Optional) Whether you want to give partial credit. Defaults to true. |

##### Output Matching

```yaml
- name: Test - Output
  id: output-test-example
  uses: compscirocks/autograding-io-grader@main
  with:
    test-name: Test - Output
    setup-command: javac ClassToRun.java
    command: java ClassToRun
    input: |-
      1
      2
      3
    expected-output: |-
      1
      2
      3
    comparison-method: loose
    loose-trim: true
    loose-ignore-blank-lines: true
    loose-squash-spaces: true
    output-format: text
    timeout: 2
    max-score: 50 
```

Several of these overlap with the unit testing settings, so I'm not going to note them here.

| Field | |
| --- | --- |
| uses | `compscirocks/autograding-io-grader@main` |
| setup-command | (Optional) Command to run before the test is executed. You'll usually use this to build the Java files or pull any dependencies. |
| command | The command to run the submitted code |
| input | Input provided to the program when it runs. This is always put into `stdin` and optionall into a file (see filename option below). This example has 3 lines of input, all tabbed 2 spaces below the `input` heading. Note the `|-`. That tells YAML that the next lines are part of the same option. |
| output | Expected output. Same notes with multiline. |
| comparison-method | Can be `loose`, `exact`, `includes` or `regex`. The settings below that start with `loose-` only apply if this is set to `loose`. |
| loose-trim | Trims whitespace off both sides of any lines. There is also `loose-ltrim` and `loose-rtrim` options if you only want to trim whitespace from one side |
| loose-ignore-blank-lines | Whether you want blank lines to matter in the comparison. |
| loose-squash-spaces | If true any cases of more than one space will be compressed down to one before comparison. |
| filename | (Optional) If you include a filename that file with the input contents will be added to the folder before tests are run. If there is already a file with the same name it will be overwritten. This allows you to have students read from files instead of using `stdin`. The [NodeJS template](https://github.com/KatyISD/template-nodejs/blob/main/.github/workflows/classroom.yml) uses this. | 
| output-format | Just ignore this. It's not used anymore. |

##### Reporting

The last step is what sends the results back to GitHub classroom. 

```yaml
- name: Autograding Reporter
  id: autograding-reporter
  uses: compscirocks/autograding-grading-reporter@main
  env:
    UNIT-TEST-EXAMPLE_RESULTS: "${{steps.unit-test-example.outputs.result}}"
    OUTPUT-TEST-EXAMPLE_RESULTS: "${{steps.output-test-example.outputs.result}}"
   with:
     runners: unit-test-example,output-test-example
```

| Field | |
| --- | --- | 
| env | Environment variables to look at for reporting. More on this in a bit. | 
| runners | Comma separated list of the test ids. |

**Environment Variables**

The lines under `env` are the cludgyist things in this whole file. The reporting script is expecting to find information about each test in environment variables, so we have to tell it where it can be found.

Remember that we used `unit-test-example` and `output-test-example` as the IDs for the two example tests. Under `env` you'll have each of those as a property, all caps, with `_RESULTS` at the end. On the right side of the colon you're passing the value into that variable. It will always be `"${{steps.test-id.outputs.result}}"` replacing `test-id` with the actual test id. 

## The whole file

You can see the entire thing in the [template repository](https://github.com/KatyISD/template-java-codespaces/blob/main/.github/workflows/classroom.yml). Didn't make sense to copy and paste it here. It is worth looking at though. Indention is really important in YAML. 