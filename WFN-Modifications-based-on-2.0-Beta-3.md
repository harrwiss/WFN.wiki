
20.11.2019

**Notifier**
* Implemented a tray notiy icon for notifier which is shown when minimizing
* Keep notifier minimized (silent) when the tray icon is shown
* Anmimated the tray icon when blocking events triggered

**Settings**
* Cleaned up settings (double-entrys under different nodes)
* Improved parsing of settings which lead to illegal reference exception for missing nodes

**Connections and Map**
*	Added DNS host name resolution for ip addresses

**LogHelper**
* Improved null checks, most importantly on Settings.Default.FirstRun which lead to app crash and other nasty behaviour

---
09.11.2019

**Security Log**
* 	Added tcp only filter checkbox and remote host name column
* 	Added DnsResolver to resolve remote ip's to hostname using dns asynchronous
* 	Improved filter lookup to include wfp state which includes filters from other filter providers besides windows firewall (e.g third party firewall)

**Options**
* 	Added Enable DNS host name resolver setting for Security Log
* 	Added Enable successful connection events setting for Security Log (auditpol /success:enable)

**TestProject**
*    Added additional tests for NetshHelper and DnsResolver
*    Cleanup namespace

**Various**
*    Removed old ip database (IPDatabase.gz)
*    Cleanup and fix some warnings

---
20.10.2019

**Map Improvement**

* Added GeoConnection2 to use the Maxmind GeoIP-City database and API instead of the CSV files
* Changed the Map to use GeoConnection2

**New TestProject**

* Added a TestProject for unit testing the new GeoConnection2

**FirewallHelper**

* Add code for IANA protocol SDRP connections

---
04.10.2019

**Security event log**

* Added coloring and font style to the Dir, Action column

[[images/2019-10-04-eventlog.png]]

[[images/2019-10-04-eventlog-details.png]]

---
30.9.2019

**Security event log**

[[images/eventlog.png]]

* New columns: PID, App, Service, FilterId, Dir, and Action
    * App: Shows the filename for better readability and displays the full path as a tooltip
	* Service: Detects the service name based on PID (given the service is still started)
	* Dir: Direction In/Out
    * FilterId: Filter rule id which caused the connection to block
	* Action: Displays whether the connection was blocked/allowed based on the eventid logged e.g. 5157. In addition, other eventid's are supported as well when such events are produced (depends on the audit policy settings)
* Improved the performance and also increased the nr of rows to 1500
* Improved the extraction of app icons by expanding env variables in the path
* Clicking on a row stops automatic refresh to avoid that scrolling is interrupted

***Event details and filter name***
    
Clicking on a cell in the action column shows additional details from the event log and also tries to identify the blocking filter rule using NetShellHelper

[[images/eventlog-details.png]]

**Options**

[[images/options.png]]

* Added console width/height settings (needs restart after change)
* Some layout improvements and tooltips added
* Removed (commented out) MinimizeToTry because it's not working
