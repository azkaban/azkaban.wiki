## Introduction

The new scheduling feature will allow greater flexibility in scheduling a flow. It uses a syntax that is almost identical to the syntax used by the Unix Cron utility. You will be able to schedule flows to run only on weekdays, for example a use case such as "We have an use case where our job need to be run every 4 hours, but Wednesday and Friday only."

## Usage

Users are able to define a cron expression based on [Quartz Cron](http://www.quartz-scheduler.org/documentation/quartz-2.x/tutorials/crontrigger.html) syntax in the new Schedule UI. 5 cron fields are specified: Minutes, Hours, Day of Month, Month, Day of Week. Since **Second** is not supported in Azkaban, we tagged a static "0" to the most left of the cron text box below. When one field is changed by user, the Cron text box will immediately reflect the updated expression. 

The bottom panel displays the next 10 triggered timestamp based on the current time and cron expression.
![NewScheduleUI](https://github.com/azkaban/azkaban-images/blob/master/cron_schedule_example.jpeg)

### Quartz Cron Syntax Warning:
Currently Quartz doesn't support specifying both a day-of-week (DOW) and a day-of-month (DOM) value. That is to say, **?** must exist at least one of DOW and DOM fields. See [Quartz Documentation](http://www.quartz-scheduler.org/documentation/quartz-2.x/tutorials/crontrigger.html#notes).

## Consistent local time after a daylight saving time change

Existing schedules will continue with their old behavior. The scheduled time moves by an hour after a DST change. Since our data ingestion and reporting are based on the pacific time, this time shift causes us to either miss input data or delay the result. 

The new implementation will keep the schedule consistent after a daylight saving time change. For example, a scheduled daily job for 5 PM pacific time will always run at 5 PM. 


## Known limitations

When daylight saving time starts (  e.g. March 12, 2017 ),  the pacific local time will jump from 1:59:59AM to 3:00:00AM. Scheduled Jobs using the new UI between 2AM and 3AM that day will be skipped. There is no issue when when daylight saving time ends. If this is a concern, you may avoid scheduling jobs during that time period or manually run the skipped job.

#### if Azkaban server runs under UTC Timezone, users are not able to see DST changes, and no skipping will occur.
