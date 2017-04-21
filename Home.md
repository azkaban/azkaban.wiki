**Welcome to the Azkaban3 Wiki!**

Azkaban3 is a batch workflow job scheduler. It is the successor of the original Azkaban. Often times there is a need to run a set of jobs and processes in a particular order within a workflow. Azkaban will resolve these job dependencies and provide an easy to use web user interface to maintain and track your workflows.

Here are a few listed features:
* Web UI
* Easy workflow uploads
* Easy to set up job dependencies
* Schedule workflows
* Authentication/Authorization (permissions on jobs)
* Ability to kill and restart workflows
* Modular and pluginable
* Project workspaces
* Logging and auditing of workflow and jobs

### Wiki Navigation
[[Get Latest Release](https://github.com/azkaban/azkaban/releases)]
### How we use it?
Azkaban has been running at LinkedIn since 2009. 
The newest version of Azkaban3 has been running since late 2014. It has been completely rewritten to take into account permissions, multiple executors etc 
LinkedIn has been using it primarily to run our various scheduled Hadoop work flows, ETL flows, Spark flows, machine learning flows and even some real time data flows.

Today at Linkedin we run over 25000 flows a day across Azkaban clusters
