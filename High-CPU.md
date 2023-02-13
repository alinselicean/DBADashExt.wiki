## Description
The High CPU Alert is raised when the CPU on any of the monitored servers breaches the threshold set in the configuration tables. Once the High CPU alert is triggered, the alert is considered to be ON for the affected servers. When the condition clears on any of the affected server, where this alert is ON, the **High CPU - Recovery** notification is sent out and the status for High CPU is set to OFF. This process checks and notifies for both situations.

## Check frequency
By default, CPU is checked every minute. This can be changed by changing the frequency of the SQL Agent job.

## Job
The SQL Agent job implementing this check is called "dba - alert cpu".

## Threshold source
The threshold for this alert is set in the DBADashExt database and is independent of the ones defined in the DBADash configuration tables.

## Troubleshooting
The first step in troubleshooting this alert is to check the Performance Summary tab in the DBADash tool for the affected server:
* look for high profile queries consuming a lot of CPU
* look for I/O intensive queries (increased levels of CPU may be just a symptom and the root cause can be a query doing a lot of I/O)

## Useful scripts
1. [Brent Ozar's sp_BlitzCache](https://github.com/BrentOzarULTD/SQL-Server-First-Responder-Kit#sp_blitzcache-find-the-most-resource-intensive-queries) 
2. [Adam Machanic's sp_WhoIsActive](http://whoisactive.com/docs/26_delta/)
3. ...

## Sample alert
This is a sample alert:

![image](https://user-images.githubusercontent.com/20295322/218340430-d0591121-dd6c-458e-b777-f4ed5bb8e29c.png)
