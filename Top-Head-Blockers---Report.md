## Description
This is pretty similar to what the Top Head Blocker alert is reporting when it's triggered. The difference between the 2 instances are as follows:
* the alert runs as part of the **Alert Blocking - Duration** and **Alert Blocking - Processes** alerts
* the report runs once a week (Monday 8am, server time) - configurable thru the SQL Agent scheduling mechanisms 
* the alert does not stores last check datetime in the alert history table (ext.alert_history)
* the report stores the last check datetime in the alert history table
* the alert looks for top head blockers in the past 15 minutes (configurable) and includes processes with a cumulated blocked time of 5000ms (5s) or greater (configurable as well)
* the report looks for top head blockers since last check (stored in the ext.alert_history table) and includes processes with a cumulated blocked time of 10000ms (10s) or greater

## Check frequency
By default, process runs every minute, but notifications are sent out based on the [repeat_notification_interval] setting (at the alert level, expressed in minutes). 

## Job
The SQL Agent job implementing this check is called "dba - alert blocking". 

## Threshold source
The threshold for this alert is set in the DBADashExt database and is independent of the ones defined in the DBADash configuration tables.

## Troubleshooting
The first step in troubleshooting this alert is to check the Performance Summary tab in the DBADash tool for the affected server look at the Blocking chart. If you see bubbles, it's troubles.

## Useful scripts
1. [Adam Machanic's sp_WhoIsActive -- leader of the block](http://whoisactive.com/docs/23_leader/)

More info on the blocking topic:
1. [Adam Machanic's sp_WhoIsActive blog -- blockers](http://whoisactive.com/docs/14_blockers/)
2. [Adam Machanic's sp_WhoIsActive blog -- why am I blocked](http://whoisactive.com/docs/19_whyblocked/)
3. [Adam Machanic's sp_WhoIsActive blog -- the key to your locks](http://whoisactive.com/docs/22_locks/)

## Sample alert
This is a sample alert:

