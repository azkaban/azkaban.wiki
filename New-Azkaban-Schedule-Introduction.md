## Introduction

The new scheduling feature will allow greater flexibility in scheduling a flow. It uses a syntax that is almost identical to the syntax used by the Unix Cron utility. You will be able to schedule flows to run only on weekdays, for example a use case such as "We have an use case where our job need to be run every 4 hours, but Wednesday and Friday only."

## Usage

Users are able to define cron expression based on [Quartz Cron](http://www.quartz-scheduler.org/documentation/quartz-2.x/tutorials/crontrigger.html) syntax. Users can set 5 cron fields: Minutes, Hours, Day of Month, Month, Day of Week. Since **Second** is not supported in Azkaban, we tagged a static "0" to the most left of the cron text box below, that is to say, the cron is always 0th second. When one field is changed, the Cron text box will immediately reflect the updated expression. The bottom panel display the next 10 triggered time stamp based on the current time and cron expression.

## Consistent local time after a daylight saving time change

Existing schedules will continue with their old behavior. The scheduled time moves by an hour after a DST change. Since our data ingestion and reporting are based on the pacific time, this time shift causes us to either miss input data or delay the result. 

The new implementation will keep the schedule consistent after a daylight saving time change. For example, a scheduled daily job for 5 PM pacific time will always run at 5 PM. 



