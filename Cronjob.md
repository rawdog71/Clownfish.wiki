Jobs can be scheduled in the cronjob list.

Table **cf_quartz**

| attribut      | description  |
| ------------- | -------------|
| name          | Name of job  |
| schedule      | Crontab schedule string [Quartz cron trigger tutorial](http://www.quartz-scheduler.org/documentation/quartz-2.3.0/tutorials/crontrigger.html) |
| site_ref      | Reference to the site that defines the job  |
| active        | is the job activated (1) or deactivated (0) |

Steps to define a job:
* create a template 
* create a site
* create a job 
* init Clownfish server