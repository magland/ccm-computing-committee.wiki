Maintain a spreadsheet of usage: https://docs.google.com/spreadsheets/d/1Qa7Ub2wKZ6lizkjY9WCXdcvC5Q2clo-Q_FM0xSU5kPE/edit#gid=0

This has multiple "sheets". The top row in each sheet is the command to run to generate the data for that sheet.
rusty-compute, popeye-compute, rusty-storage, popeye-storage

Google form / survey to all members of CCM:
* Name
* Please review your usage for the past year (link to the spreadsheet) - draw attention to multiple sheets
* What are your plans for the coming year? [about the same usage, increased usage, decreased usage]
* Conditional on answering increased usage: Either give a percent increase or estimate the number of compute hours
* Same for popeye / same for storage
* What are the obstacles preventing you from utilizing the resources for your projects?
* If there are periods of time where you anticipate using the resources more heavily please reach out to Jeremy and Dhairia.
* If you experience any issues or would like to request training on using the resources, please reach out to Jeremy and Dhairia.

From Nick:

```
It is our hope that this committee will play a couple of roles:

* Periodically (at least yearly, but ideally a bit more frequently) survey current use and collect estimates for future computing and storage needs (projecting out for a couple of years, when it seems reasonable to do so)

* Provide some oversight to verify that actual usage is inline with the research objectives of CCM and the estimates previously provided (obviously, there will be a bit of lag implementing the latter)

- Help coordinate the activities of major projects to try to avoid coincidental bursts in demand

- Remind users and projects to clean up storage from time to time and promote the use of the tape archive

- Provide an additional channel for letting us know if there are any issues of common concern with the computing infrastructure

This would apply to all of our resources: CPUs and GPUs nodes at Flatiron and SDSC, as well as home and ceph storage at both locations.

To help the committee, we can provide reports of compute and storage usage. We can also configure FIDO to allow members of the committee access to usage data for CCM staff.

=======================================================================================

These were developed for internal SCC use, so you can expect some rough edges, but they can provide you with a fairly detailed picture of compute and storage use.

1) Compute (CPU or GPU) on a month by month basis:
# Command options:
~carriero/bin/computeUsage -h
# Complete rusty CPU usage across all centers for the last year
~carriero/bin/computeUsage rusty
# CCB popeye GPU usage
~carriero/bin/computeUsage -c ccb -r gpu popeye

This runs a series of SLURM commands and collates the output. It writes a CSV table to standard output and progress information to standard error.

Note that if you want data for popeye, you must be running in a shell set up to allow password-less access to popeye. 
For one way to do that, please see the .ssh/config section of:

https://docs.simonsfoundation.org/index.php/RemoteConnect

2) Storage (home or ceph at FI or SDSC) on a daily or weekly basis:
# Command options:
~carriero/bin/storageUsage -h
# Daily ceph usage across all centers for the last two weeks
~carriero/bin/storageUsage ceph
# CCA users with a change (increase or decrease) of greater than 1 GB in their SDSC home file system, ordered by the size of the change.
~carriero/bin/storageUsage -c cca -t 1e9 sdhome -o delta

Feedback would be very welcome.
```