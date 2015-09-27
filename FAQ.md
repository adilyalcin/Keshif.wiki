**How can I modify the keshif code to load data from a spreadsheet hosted either on our own server or from somewhere other than a google doc?**

A:  It is possible to use data outside of Google Sheets. The simplest approach is moving your data to csv files hosted at your server. To do this, export each sheet to csv (one csv per table), place it in the web directory, and update your data source to read from a directory instead of google sheets. If you export all the sheets to files with the same names, everything should work without any other change than pointing data source to local files. 
