### Introduction
It is common for a scheduled flow to have data dependencies. Flow trigger is designed to make it easier for jobs in an Azkaban workflow to start only when the data they depend on becomes available. 

### Motivation:

Introduction
It is common for a scheduled flow to have data dependencies. Flow trigger is designed to make it easier for jobs in an Azkaban workflow to start only when the data they depend on becomes available. 

Motivation:
Improve user productivity by standardizing how Azkaban flows specify data dependencies. Users don’t have to build their own jobs that check if the data their flows depend on are available. 
 
Reduce overall flow latency and error rate. Some flows are scheduled based on estimated data availability time. The flows will fail when the data is not available when they start. To reduce such failure rates, users will add some buffer time e.g. schedule a flow to start at 10 AM when the dependent dataset is typically available at 8 AM. Despite the buffer, the flow may still fail if the data is delayed for longer than 2 hours.  This feature allows these flows to be scheduled at an earlier time than they currently do so. In the example, the flow can be scheduled to run at 8 AM without worrying out failures due to data availability.  By removing the failures caused by data delays, the feature makes it easier to see true flow logical failures. 

Improve overall infrastructure efficiency and stability.  Azkaban can check the data availability efficiently. See the detailed design section below for details. A typical implementation of a custom job that checks for data availability relies on polling HDFS/Hive Metastore. A bad implementation or too many such jobs running concurrently can put pressure on the HDFS namenode/ Hive Metastore. 

Encourage users to provide the data dependency information as metadata that Azkaban can understand. Azkaban can leverage this information in the future to gain more flexibility or optimize the system. E.g. 
1. schedule the flow in a cluster where the data lives. 
2. bring the data to the cluster that the flow runs. This can happen if the flow relies on GPU in a certain Hadoop cluster for example.
3. build data lineage graph


# Proposed Design

# Core concept

Data Dependency: dependency for short. The dataset a flow depends on. E.x. last 3 days’ daily Hive Partitions. 

Trigger Schedule: The schedule to perform availability check on all dependencies of a trigger.

Trigger: Precondition to start an execution of a flow. A trigger is composed of a list of data dependencies(list can be empty), a trigger schedule, and max wait time. All data dependencies must be satisfied to start an execution of the flow.

An example of a trigger could be:
Trigger:
     Data dependency1: last 3 days’ daily Partitions of Hive View v1
     Data dependency2:  last 2 days’ daily Partitions of Hive View v2
     Trigger schedule: 00:00 everyday
     Max wait time: 10 days

Trigger Instance: An execution of a trigger performing availability check on all associated data dependencies. It holds execution context such as a historically unique trigger execution id, execution status, start/end time, and a list of dependency instances.

Dependency Instance: An execution of a dependency performing availability check on a data dependency. It holds execution context such as execution status and start/end time, all dependency Instances within the same trigger instance share the same execution id as trigger instance.

Max wait time: How long the trigger instance will wait for all dependencies to be available before cancelling the trigger instance and marking it as timeout.

# Express trigger at flow level
We spent lot of time thinking if data dependency should be modeled as as a job - or should it be designed at a flow level. After lots of thinking we have decided to design this at a flow level. Main reasons for that are:
Facilitate future enhancements such as moving flow execution to YARN, non-scheduled trigger like flow to flow dependencies or kafka event triggering.

Conceptually it’s cleaner to separate flow waiting from flow execution so that flow running time and flow monitoring can be handled easily.

Expressing trigger at flow level will be supported via Flow 2.0 definition.

Flow config file will have a trigger definition as below:

flow.cfg
---
# This section defines a trigger
Trigger:
  max.wait.mins:  ….       
  schedule: 0 0 1 ? * * 
  dependencies:
   name: hive-view-1 # an unique name to identify the dependency
   type: hiveview
   params: 
   view : view-name-1 
   unit: daily

    name: view-name-2
    type: hiveview
    params: 
    view : view-name-2 
    unit: daily

# This section defines custom config visible to the entire flow
config:
  user.to.proxy: azktest
  email: xxx

jobs:
  - AZTest_hadoopWC1:
      config:
        # Azkaban currently supports parameter replacement
        param.hadoopOutData: /tmp/wordcounthadoopout
        param.inData: /tmp/wordcountpigin
        param.inDataLocal: data/testText
        param.outData: /tmp/wordcountpigout

Trigger definition
Following subsections construct definition of a trigger:
Max.wait.mins(optional): A positive value denoting maximum time to wait for all dependencies to be available before cancelling the trigger. Please note this is the minimum amount of time AZ will wait before cancelling the trigger, and AZ will strive but not guaranteed to be exact on time. 
If not specified, a long enough default value(e.x. 10 days) will be imposed by Azkaban to prevent wastage of system resource and trigger’s indefinite waiting. If user-specified timeout is higher than the system default value, AZ will use the default value and prompt user when uploading the project.

Schedule(Required): schedule to run a trigger 

Dependencies(Optional): Data dependencies to wait for before triggering a flow. All of specified dependencies need to be available to trigger a flow. If specified, it must be followed by one or multiple dependency definition including:

name(required): a name to identify the dependency definition which must be unique at flow level. The name will be used to differentiate multiple dependencies within same trigger instance.

type(required): Possible type includes: dali-dataset, MySQL-dataset which should be consistent with the legitimate type defined by dependency plugin developer.

params(optional): If specified it must followed by one or more params definition.  Dependency plugin developer need to define the parameter validation rule.

# Why does the trigger need to be scheduled if they are designed to run only when the data is ready?

The main reason is to provide the reference time ( the scheduled start time ) to allow the system to translate the user provided parameters to a start time and end time parameters to define a data set.


# Misc

Trigger definition can only be changed by (re)uploading the project zip containing that flow config file. CRUD on trigger definition from UI/API is not supported in V1. Supporting this requires collaboration with flow 2.0. 

Duplicate dependency name is disallowed at flow level and user will get error message when uploading flow config as such.

Duplicate combination of dependency type and parameters is disallowed and user will get error message when uploading flow config as such. Below is an example of invalid trigger where dep1 and dep2 are of same type and parameters except the name.
Trigger:
  schedule: <-00:00 every day->
  dependencies:
   name: dep1
   type: dali-dataset
   params: 
   view : test 
   unit: hourly
   name: dep2
   type: dali-dataset
   params: 
   view : test 

Trigger without dependency is a regular schedule. Flow will be started on schedule without waiting for any data dependency. 
Only one trigger per flow is supported. Being said, once a flow is tied with a trigger in the config file, the flow cannot be be scheduled from UI/API.

We won’t support multiple triggers per flow unless there is a strong requirement to do so(e.x. user might want one flow to have two different trigger schedules).

SLA support for trigger-based flow won’t be available for now as it’s an optional feature but requires non-trivial amount of support on flow 2.0 side.

Trigger definition validation

Trigger parameter validation will be performed on uploading a project file. Things to validate includes: max wait mins is a positive integer, schedule is a valid cron expression, dependency name is unique, dependency type is valid, only one trigger is defined, required properties are filled out, specified property is a valid property.

Dependency-related parameter validation needs be performed by dependency plugin when the associated dependency instance is constructed.  For dali dependency, validation includes delay/window is non-negative, view/unit is valid, dali view name is valid, required properties are filled out, specified property is a valid property. If validation fails, the dependency instance will not be constructed successfully and the associated trigger instance will be treated as fail. 

Parameters in bold are validated on upload time, non-bold on dependency instance creation time.

Trigger:
**  schedule: <-00:00 every day->**
  **dependencies:**
   **name: dep1**
   **type: dali-dataset**
   params: 
   view : test
**   name: dep2**
   **type: dali-dataset**
   params: 
   view : test 

Trigger/Dependency instance

A trigger instance and its dependency instances will be created on scheduled trigger start time. The trigger instance will wait until all dependency instances are available, at which point a new flow instance is created, or the maximum allowed wait time is exceeded. Once successfully created, trigger instance will equipped with an UUID to identify itself, initial status as running, and a list of dependency instances whose status are running as well.

Trigger instance can be cancelled manually by user, by timeout when max waiting time is exceeded, or by internal dependency failure. 

Trigger/Dependency instance has following status(Running, Cancelling, Cancelled, Succeeded). 
Here is the illustration of each status:



# Dependency/Trigger Instance
Running
The instance is waiting for data to be available
Cancelling
The instance is being cancelled
Cancelled
The instance is cancelled successfully
Succeeded
Instance successfully detects the data availability within the timeout

Since trigger instance is nothing but a collection of dependency instances, it doesn’t have variables to keep status, start or endtime, all of which can be quickly inferred from its belonging dependencies’ status, start/endtime, which unburdens us from maintaining extra variables.

Dependency Instance status transition diagram:
![](https://raw.githubusercontent.com/wiki/azkaban/azkaban/trigger_status.jpg)

When trigger instance exceeds the max waiting time or a user issues cancelling to a running trigger instance, its including dependency instances are marked as cancelling. The reason to introduce a transitional cancelling status instead of marking instance as cancelled immediately is it’s still possible for a cancelling status to transited to succeeded. And we want to let dependency itself to decide whether to mark the dependency instance as cancelled or succeed when users request a cancel.

It’s also up to dependency to decide whether to cancel the dependency if external failure happens. E.x, HDFS dependency, hdfs cli might not be working during the dependency instance is running. The dependency can either cancel the instance after several retries or keep waiting until the partition check is back to work or max wait time is exceeded. But for non-recoverable cases like MySQL username becomes invalid, the dependency could choose to cancel itself early without waiting for timeout.

To differentiate different cases of cancellation, dependency instance will also keep the cancellation cause - manual(cancelled by user), timeout(cancelled due to timeout), failure(cancelled due to dependency failure), cascading(cancelled due to other dependency instances’ cancellation).


Misc

We will support cancelling a trigger instance from UI/API. It’s not desirable to have users who want to cancel a flow execution wait for the completion of its trigger instance. 
Cancelling a dependency instance is not supported. The result of a dependency instance being cancelled is entire trigger instance being cancelled, so it makes no sense to cancel the individual dependency instance given cancelling trigger is already supported.
Cancelling a trigger instance is only permitted by project admin or users with “execute” permission.
Dependency/Trigger Status includes: running, cancelling, cancelled, succeeded. There’s no waiting status for dependency and trigger. Trigger/dependency instance is initialized as running or cancelled status.
Users are allowed to manually execute flow tied with a trigger or override its execution option in one off manner. It’s reasonable for users to disable jobs requiring data dependendencies and run the rest part of workflow.
We won’t support overriding execution option,  failure options, flow parameters from UI/API on triggered-based flow in a persistent manager. In the future, execution option such as failure/concurrent options, jobs to be disabled will be configurable from flow 2.0. 
Trigger-based flow will only use default concurrent option(skip execution if same flow is already running) and default failure option(finishes only the currently running job. It will not start any new jobs).
Trigger instance is allowed to run concurrently. It doesn’t hurt to have trigger run concurrently as long as the flow is not allowed to run in parallel. For simplicity, unlike flow execution which offers three concurrent options(see image below), this is the only concurrent option we will provide for trigger.
![](https://raw.githubusercontent.com/wiki/azkaban/azkaban/execution_option.png)

When a new project zip is uploaded during running of a trigger, the running trigger instance would pick up the old version of the flow to execute for consistency.
When a job's properties are changed from UI/API during the running of a trigger instance, the running trigger instance would pick up the latest prop version of the flow to be triggered.
Deletion of a project will automatically remove all of its associated schedules and go through even though associated trigger instances or flows are running. Current behavior of Azkaban is to disallow any project deletion while the project contains any flow currently being scheduled or running. User needs to remove associated schedules first and wait for all associated flows to finish or cancel any running flows in order to delete the project. However if schedule info is part of the project zip, it’s impossible for user to unschedule without removing the project which becomes a deadlock scenario. 
Unlike current AZ flow execution history which always shows the latest flow properties even for past executions, trigger execution history will support historic versioned properties. 

Dependency plugin interface
We will implement data dependency interface and keep interface code inside main Azkaban open source repo and allow both internal and OSS developers to implement the interface for their own dependency type as plugin. 


DependencyInstanceContext and DependencyCheck are the two interfaces provided by Azkaban to be implemented by plugin developers.

interface DependencyInstanceContext
The implementing class should hold context pertaining to a particular dependency instance
void cancel() cancel the instance.



interface DependencyCheck
The implementing class should be singleton per dependency type.
void init(DependencyPluginConfig config) Initialize the dependency plugin with plugin config

DependencyInstanceContext  run(DependencyInstanceConfig config, 
                               DependencyInstanceRuntimeProps runtimeProps,
                               DependencyInstanceCallback callback)

Non-blocking run of dependency check, returns context of the running dependency. 

void shutdown()
Shutdown the dependency plugin. Clean up resource if needed.



DependencyInstanceCallback and its implementation will be provided by Azkaban.

interface DependencyInstanceCallback

void onSuccess(DependencyInstanceContext depContext)
action to invoke on Azkaban side when dependency check instance is successfully finished.
void onCancelled(DependencyInstanceContext depContext)
action to invoke on Azkaban side when dependency check instance is successfully cancelled.






