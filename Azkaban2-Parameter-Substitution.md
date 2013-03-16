Like in the original azkaban, Azkaban2 also does parameter substitution for user config files.

## Syntax:
In any of your .job file or .properties file, if you have 

B=SOME_VALUE

 A=${B}

Azkaban2 will substitute it to

B=SOME_VALUE

A=SOME_VALUE

during job execution.

 

## WHAT ONE NEEDS TO KNOW:
### Substitution scope:
A very obvious question is: in a very structured job package such as the following, how does Azkaban2 handle parameter substitution?

myjob.zip

    extlib/

    udflib/

          java/

          python/

    pigscript/

    something.properties

    jobs/

        jobs.properties

        job1.job

        job2.job

Here are the rules:

0) Azkaban2 has some global settings that it wants to pass to every user. These are mostly cluster specific and job type specific settings. For example, hadoop-core jars that are often not backwards compatible, hadoopsecuritymanager jars that talk to the corresponding hadoop installation, pigLi job resources, VoldemortBuildandPush job resources, etc.

Most of these system settings are additive – they won't overwrite user settings even if user uses the same key.

Some are not additive – in that case user settings override and overwrite system settings.

1) .properties files are global, no matter where they are

2) .job files are job specific. All jobs inherit all .properties files.

Therefore, settings in .properties files will show up in every job. Settings in a specific job does not automatically spill into another job.

3) During run time, a preceding job can generate a set of properties in <key,value> pairs and these generated properties will be inherited by its immediate dependent job.

### Be careful not to abuse parameter substitution!

Parameter substitution makes it easy to have one's job packages organized and structured, as well as flexible runtime changes. 

But if one puts the same keys in the same inheritance chain, they may overwrite each other.

For example,

A=${B}

A=SOME_VALUE

If these two settings appear in the same inheritance chain, instead of getting A=SOME_VALUE, one might just get A=${B}.

It is always good to give them different names to make the config files readable by other team members.

## Parameters that are not substituted:
Some parameters are excluded from parameter substitution (the list may grow)

type

user.to.proxy

dependencies

These settings are critical for Azkaban2 to manage workflows and should not be changed unless user uploads a new package.