Only the Ticket Analysis\_Closed.pbix and Ticket Analysis\_Open.pbix files may show connection errors because they pull data from an organizational server that I have no longer access to since I left. I am trying to connect to static data instead which is the ticket\_INC/REQ files under 'source' directory. This will require the data fields of the PBI files to be modified again. In the meantime, the snapshots of those dashboards are in the pptx files.  

The source of the rest pbix files are in source folder which you can specify as data source in PBI desktop after downloading:



|File|Source|
|-|-|
|Ticket Analysis\_closed.pbix|Private organizational server (most likely Azure). Inaccessible.|
|Ticket Analysis\_open.pbix|Private organizational server (most likely Azure). Inaccessible.|
|Network Usage.pbix|Source/Historical network usage.xlsx|
|Print Analysis.pbix|Source/Print volume\_Jan1 to Nov30\_2023.xlsx|
|Vulnerability glance.pbix|Source/vuln\_mitigation/\*|



