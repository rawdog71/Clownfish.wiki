# Clownfish Content Management System - Cronjobs

Jobs can be scheduled in the cronjob list.

Table **cf_quartz**

| attribute     | description  |
| ------------- | -------------|
| name          | Name of job  |
| schedule      | Crontab schedule string [Quartz cron trigger tutorial](http://www.quartz-scheduler.org/documentation/quartz-2.3.0/tutorials/crontrigger.html) |
| site_ref      | Reference to the site that defines the job  |
| active        | is the job activated (1) or deactivated (0) |

Steps to define a job:
1. create a template 
2. create a site
3. create a job 
4. init Clownfish server

When the Clownfish server starts, it iterates over the **cf_quartz** table and schedules all activated jobs with the defined rule.
If a job is triggered the corresponding site is called to run the linked template.