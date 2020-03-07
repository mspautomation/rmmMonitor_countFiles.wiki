# Idea / Purpose
Monitor the Count of files in a directory on any server. 

Examples:
* Transfer between GDI Warenwirtschaft (ERP) and m-files (xml and pdf files)
* Inbox of any DMS folder (ELOoffice, ELOprofessional, ...) to be aware of to big backlogs in processing incoming documents
* Any Directory with Logfiles


## Monitoring Results
![Results displayed in datto RMM](https://github.com/mspautomation/rmmMonitor_countFiles/blob/master/doc/monitor-realtime-countfiles.png)

# Requirements
* Powershell
* datto RMM

## Tested systems
* Windows 10 (DE)
* Windows Server 2016 (DE)


# datto RMM Component
## Installation
1. Import the .CPT-File in your datto RMM
2. Create a NEW COMPONENT MONITOR on each machine you want, or use policies to deploy.
3. TEST and do your job: Replace that mspSOP-Link to your own documention library.

## Configuration
![Configure Monitoring Trigger](https://github.com/mspautomation/rmmMonitor_countFiles/blob/master/doc/monitor-details-trigger.png)
![Ticket Creation ](https://github.com/mspautomation/rmmMonitor_countFiles/blob/master/doc/monitor-details-ticket.png)
