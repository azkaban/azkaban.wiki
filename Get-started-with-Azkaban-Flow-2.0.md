Using Azkaban Flow 2.0 can be simple and straightforward. Just start with below severals steps:

Step 1: create a simple file called foo.project. The "azkaban-flow-version" is to indicate that you are creating a Flow 2.0 Azkaban project.
```
azkaban-flow-version: 2.0
```
 
Step 2: create another file called bar.flow. Add a section called "nodes", which will contain all the jobs you want to run. Here is an example of a simple command job. You need to specify "name" and "type" for all the jobs. Most jobs will require the "config" section as well. We will talk more about it later.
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

You might ask, what if I want to execute a bunch of jobs in sequential order, or one job depending on the others? 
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
    # Describe the type of the job
    type: command
    config:
      command: pwd
```
You can zip the new bar.flow and foo.project again and then upload to Azkaban. Did you notice the change of flow graph on web UI? Try execute the flow, you will see job details and logs from the flow execution result.

 

