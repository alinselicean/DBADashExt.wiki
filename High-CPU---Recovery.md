## Description
The High CPU - Recovery notification is sent when the CPU on any of the monitored servers recovers and goes below the alert threshold set in the configuration tables. Once the High CPU recovers, the alert state is considered to be OFF for the affected servers. This notification is sent out part of the **High CPU** alert.

## Check frequency
By default, CPU is checked every minute. This can be changed by changing the frequency of the SQL Agent job.

## Job
The SQL Agent job implementing this check is called "dba - alert cpu".

## Threshold source
The threshold for this alert is set in the DBADashExt database and is independent of the ones defined in the DBADash configuration tables.

## Troubleshooting
No user action is required

## Useful scripts
n/a

## Sample alert
This is a sample notification:
