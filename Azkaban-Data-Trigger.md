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

Expressing trigger at flow level will be supported via Flow 2.0 definition. Flow config file will have a trigger definition as below:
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

