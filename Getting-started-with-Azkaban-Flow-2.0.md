Using Azkaban Flow 2.0 can be simple and straightforward. Just start with below severals steps:

Step 1: 
Create a simple file called foo.project. The "azkaban-flow-version" is to indicate that you are creating a Flow 2.0 Azkaban project.
```
azkaban-flow-version: 2.0
```
 
Step 2: 
Create another file called bar.flow. Add a section called "nodes", which will contain all the jobs you want to run. Here is an example of a simple command job. You need to specify "name" and "type" for all the jobs. Most jobs will require the "config" section as well. We will talk more about it later.
```
---
nodes:
  - name: jobA
    type: command
    config:
      command: echo "This is an echoed text."
```

Select the two files you've already created and right click to compress them into a zip file called Archive.zip. 
You can also create a new folder with these two files and then cd into the new folder and compress: 
```
zip -r Archive.zip .
```

Make sure you have already created a project on Azkaban (http://azkaban.github.io/azkaban/docs/latest/#create-projects)
You can then upload Archive.zip to your project through Web UI.
Now you can click execute flow to test your first Flow 2.0 Azkaban project!!! :)

You might ask, "what if I want to execute a bunch of jobs in sequential order, or one job depending on the others?" 
Well, let me introduce the "dependsOn" section with the same example above. Say I want to run jobA and jobB first. Once they are successful, run jobC.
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

"I want to run pig script, hive job, KafkaPushJob and $#%!@@..." 
Don't worry. Azkaban supports lots of job types. You just need to specify it in "type" and other job-related info go to "config" section in the format of "key: value" pairs. Here is an example for a pig job:
```
nodes:
  - name: pigJob
   type: pig
   config:
     pig.script: sql/pig/script.pig
```
You need to include the pig script in your project zip and then specify the path for the "pig.script" in the config section.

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
When you execute the flow, the "user.to.proxy" and "failure.emails" parameters will apply to all jobs inside the flow.

Up till now, you already master how to use your own Azkaban Flow 2.0 project.
Congratulations!
If you are interested in the overall design and more complicated examples, click here.


 

