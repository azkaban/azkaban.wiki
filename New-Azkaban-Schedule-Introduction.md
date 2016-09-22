## Introduction

The new scheduling feature will allow greater flexibility in scheduling a flow. It uses a syntax that is almost identical to the syntax used by the Unix Cron utility. You will be able to schedule flows to run only on weekdays, for example a use case, such as "We have use case where our job need to be run every 4 hours, but Wednesday and Friday only."

## Usage

Users are able to define cron expression based on [Quartz Cron](http://www.quartz-scheduler.org/documentation/quartz-2.x/tutorials/crontrigger.html) syntax. Users can set 5 cron fields: Minutes, Hours, Day of Month, Month, Day of Week. Since **Second** is not supported in Azkaban, we tagged a static "0" to the most left of the cron text box below, that is to say, it is always 0th second. When one field is changed, the Cron text box will immediately reflect the updated expression. The bottom panel display the next 10 triggered time stamp based on the current time and cron expression.