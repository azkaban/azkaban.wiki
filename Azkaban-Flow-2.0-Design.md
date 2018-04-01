If you are new to Azkaban, click [here](https://github.com/azkaban/azkaban/wiki/Getting-started-with-Azkaban-Flow-2.0) to get yourself started with Azkaban Flow 2.0.

## Overview
The main idea of Flow 2.0 design is to provide the flow level definition which we don’t have within current project structure. Instead of creating multiple .job/.properties files, users can consolidate all .job/.properties files that belong to a given flow into a single flow definition file. The file would be defined in YAML format, which is a much better container for structured data than a properties file. Each project zip would contain multiple flow YAML files and one project YAML file. Flows can be defined within flows in a YAML file, which is known as an embedded flow or a sub-flow.

## Project Structure
A project zip would contain multiple flow YAML files, one project YAML file and optional libraries and source code. 

### Flow YAML File
The basic structure a flow YAML file is as follows:
* Each flow is defined in a single YAML file.
* A flow file is named after the flow name. Example: my-flow-name.flow.
* Contains all nodes in the DAG. 
* Each node can be a job or a flow.
* A node can have name, type, config, dependsOn and nodes sections.
* Node dependencies are specified by listing the parent nodes in dependsOn list. 
* Contains other configuration pertinent to the flow.
* All common properties of flows in the current .properties files will be migrated to the config section inside each flow YAML file. 

Following example demonstrates how it would look in the new flow definition.

acceptance-test.flow
```
---
config:
  user.to.proxy: azktest
  param.hadoopOutData: /tmp/wordcounthadoopout
  param.inData: /tmp/wordcountpigin
  param.outData: /tmp/wordcountpigout

# This section defines the list of jobs
# A node can be a job or a flow
# In this example, all nodes are jobs
nodes:
 # Job definition
 # The job definition is like a YAMLified version of properties file
 # with one major difference. All custom properties are now clubbed together
 # in a config section in the definition.
 # The first line describes the name of the job
 - name: AZTest
   type: noop
   # The dependsOn section contains the list of parent nodes the current
   # node depends on
   dependsOn:
     - hadoopWC1
     - NoOpTest1
     - hive2
     - java1
     - jobCommand2

 - name: pigWordCount1
   type: pig
   # The config section contains custom arguments or parameters which are
   # required by the job
   config:
     pig.script: src/main/pig/wordCountText.pig

 - name: hadoopWC1
   type: hadoopJava
   dependsOn:
     - pigWordCount1
   config:
     classpath: ./*
     force.output.overwrite: true
     input.path: ${param.inData}
     job.class: com.linkedin.wordcount.WordCount
     main.args: ${param.inData} ${param.hadoopOutData}
     output.path: ${param.hadoopOutData}

 - name: hive1
   type: hive
   config:
     hive.script: src/main/hive/showdb.q

 - name: NoOpTest1
   type: noop

 - name: hive2
   type: hive
   dependsOn:
     - hive1
   config:
     hive.script: src/main/hive/showTables.sql

 - name: java1
   type: javaprocess
   config:
     Xms: 96M
     java.class: com.linkedin.foo.HelloJavaProcessJob

 - name: jobCommand1
   type: command
   config:
     command: echo "hello world from job_command_1"

 - name: jobCommand2
   type: command
   dependsOn:
     - jobCommand1
   config:
     command: echo "hello world from job_command_2"
```
### Project YAML File
A project YAML file is specified with a .project extension. It contains Azkaban flow version. It tells Azkaban how the project files are to be read. `Azkaban-Flow-Version: 2.0` implies it is the new Flow 2.0 design. If the project YAML file does not exist, we just treat it as the existing project structure. 

The project YAML file contains project level properties. For example, user and permission information can be stored in the project YAML file as we move forward to the next design phase. 

Following example shows how the project YAML file would look like in the new design.

acceptance-test.project
```
azkaban-flow-version: 2.0
 ...
```
After introducing the new flow YAML file and project YAML file, now we can have a clearer picture of how the project would structure in the new design.
A sample project zip may look like below. (Note: lib and src are optional). 
```
project_root
├── sample_project.project
├── flow1.flow
├── flow2.flow
├── ...
├── flown.flow
├── lib
│   ├── ...
│   └── paranamer-2.4.1.jar
└── src
    └── main
        ├── hive
        │   └── query.q
        └── pig
            └── pig1.pig
```
## Embedded Flow
Embedded flows would also be supported in Flow 2.0 design. An embedded flow is basically a  flow with nested sub-flows. The sub-flows could contain name, type, config, dependsOn and nodes sections as the parent flow does. The type of the sub-flow has to be specified as flow in order to be distinguished from a normal job. 

embedded_flow.flow
```
---
config:
  user.to.proxy: azktest

nodes:
  - name: shell_pwd
    type: command
    config:
      command: pwd

  # Defines the first level embedded flow within the parent flow
  - name: embedded_flow1
    type: flow
    config:
      failure.emails: noreply@linkedin.com

    nodes:
      - name: shell_echo
        type: command
        config:
          command: echo "This is an echoed text from embedded_flow1."

      # Defines the second level embedded flow within the parent flow
      - name: embedded_flow2
        type: flow
        dependsOn:
          - shell_bash
        nodes:
          - name: shell_pwd
            type: command
            config:
             command: pwd

          - name: shell_echo
            type: command 
            dependsOn:
              - shell_pwd      
            config:
              command: echo "This is an echoed text from embedded_flow2."

      - name: shell_bash
        type: command
        config:
          command: bash ./sample_script.sh
```

## Sample Flow 2.0 Project Zip
You can download [Flow20SampleProject.zip](https://github.com/azkaban/azkaban/releases/download/3.41.0/Flow20SampleProject.zip) and try it out on Azkaban!
<br><br>

## [For Azkaban Admin Only]
### Database Requirement
We introduced the new database table project_flow_files in Flow 2.0 design. It is used to store all the YAML flow files. Before you try uploading project zips with YAML files, make sure to create the new table project_flow_files in your database using below script:
```
CREATE TABLE project_flow_files (
  project_id        INT          NOT NULL,
  project_version   INT          NOT NULL,
  flow_name         VARCHAR(128) NOT NULL,
  flow_version      INT          NOT NULL,
  modified_time     BIGINT       NOT NULL,
  flow_file         LONGBLOB,
  PRIMARY KEY (project_id, project_version, flow_name, flow_version)
);
```

