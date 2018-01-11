## Logs

The logs page allow you to view the access log history of your URLs. It will show a timestamp, source IP, path, and destination redirect. It will also show admin page functions that were accessed and executed. 

You can clear the logfile by pressing the clear log button at the top of the page.  

## Caveats and things to know

* Logging can be disabled on the Settings page.
* The logfile can be changed on the Settings page.
* The logfile is a flat file, no db (for now).
* The logentry variable (set on line 125 in redirect.py) controls the text written to the log. 

