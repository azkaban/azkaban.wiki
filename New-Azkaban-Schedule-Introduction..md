Some flows only need to run at a certain frequency during a particular time period.The current way of scheduling forces flows to run frequently all the time which is a waste of resources. To conserve resources, some flows are not executed as frequently as users would like to. For example, we have such a use case  “our job need to be run every 30 minutes, but from 1-5 AM only. “ This limitation prevented some important flows from being onboarded by SREs.

The new scheduling feature will allow greater flexibility in scheduling a flow. It uses a syntax that is almost identical to the syntax used by the Unix Cron utility. You will be able to schedule flows to run only on weekdays for example. 

