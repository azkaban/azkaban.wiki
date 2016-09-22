## Introduction

The new scheduling feature will allow greater flexibility in scheduling a flow. It uses a syntax that is almost identical to the syntax used by the Unix Cron utility. You will be able to schedule flows to run only on weekdays, for example a use case, such as "We have use case where our job need to be run every 4 hours, but Wednesday and Friday only."

## Usage

Users are able to define cron expression based on [Quartz Cron](http://www.quartz-scheduler.org/documentation/quartz-2.x/tutorials/crontrigger.html) syntax. Users can set 5 cron fields: Minutes, Hours, Day of Month, Month, Day of Week. 
