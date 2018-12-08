## Basics
Using Azkaban Flow 2.0 can be simple and straightforward. Just start with below severals steps:

### Step 1: 
Create a simple file called foo.project. Add "azkaban-flow-version" to indicate this is a Flow 2.0 Azkaban project.
```
azkaban-flow-version: 2.0
```
 
### Step 2: 
Create another file called bar.flow. Add a section called "nodes", which will contain all the jobs you want to run. Here is an example of a simple command job. You need to specify "name" and "type" for all the jobs. Most jobs will require the "config" section as well. We will talk more about it later.
```
---
nodes:
  - name: jobA
    type: command
    config:
      command: echo "This is an echoed text."
```

### Step 3:
Select the two files you've already created and right click to compress them into a zip file called Archive.zip. 
You can also create a new directory with these two files and then "cd" into the new directory and compress: 
```
zip -r Archive.zip .
```

Make sure you have already created a project on Azkaban. (Click to see [How to create a project on Azkaban](http://azkaban.github.io/azkaban/docs/latest/#create-projects)).
You can then upload Archive.zip to your project through Web UI.
Now you can click "Execute Flow" to test your first Flow 2.0 Azkaban project!!!

## Job Dependencies
You might ask, "what if I want to execute a bunch of jobs in sequential order, or one job depending on the others?"<br>
Well, let me introduce the "dependsOn" section with the same example above. Say I want to run jobA and jobB first. Once they are successful, run jobC. To achieve that, simply list jobA and jobB in the "dependsOn" section of jobC. 
```
nodes:
  - name: jobC
    type: noop
    # jobC depends on jobA and jobB
    dependsOn:
      - jobA
      - jobB

  - name: jobA
    type: command
    config:
      command: echo "This is an echoed text."

  - name: jobB
    type: command
    config:
      command: pwd
```
You can zip the new bar.flow and foo.project again and then upload to Azkaban. Try to execute the flow and see the difference.

## Job Config
"I want to run Pig script, Hive job, KafkaPushJob and $#%!@@..."<br>
Azkaban supports many job types. You just need to specify it in "type", and other job-related info goes to "config" section in the format of "key: value" pairs. Here is an example for a Pig job:
```
nodes:
  - name: pigJob
   type: pig
   config:
     pig.script: sql/pig/script.pig
```
You need to write your own pig script and put it in your project zip and then specify the path for the "pig.script" in the config section.

## Flow Config
Not only can you configure individual jobs, you can also config the flow parameters for the entire flow.
Simply add a "config" section at the beginning of the foo.flow file. For example:
```
---
config:
  user.to.proxy: foo
  failure.emails: noreply@foo.com

nodes:
  - name: jobA
    type: command
    config:
      command: echo "This is an echoed text."
```
When you execute the flow, the "user.to.proxy" and "failure.emails" flow parameters will apply to all jobs inside the flow.

Up till now, you've already mastered how to use your own Azkaban Flow 2.0 project.<br>
Congratulations!!!

## Authoring tools used to generate Flow 2.0 project
At LinkedIn, we use [Hadoop DSL](https://github.com/linkedin/linkedin-gradle-plugin-for-apache-hadoop) to author flows. Users can switch between Flow 2.0 and existing 1.0 project easily with one flag.

The philosophy of the new flow format is to keep it simple and rely on authoring tools like the Hadoop DSL for more advanced use cases such as code sharing. 

Also, there are many different authoring tools such as Python-based, Java-based and web-based ones to be developed. Feel feel to contribute new tools and share with the open source community.

## Excited to explore more?
If you are interested in the overall design and more complicated examples, click [Azkaban Flow 2.0 Design](https://github.com/azkaban/azkaban/wiki/Azkaban-Flow-2.0-Design)

 

