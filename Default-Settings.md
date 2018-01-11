## Default Settings

This page controls basic settings for PyRedirector

## Definitions

* *Bind Address* - The IP that PyRedirector listens on. ```0.0.0.0``` means all IPs.
* *Bind Port*    - Controls what port PyRedirector listens on. 5000 is the default.
* *Local IP*     - The IP given back for local redirects. These redirects are given back in the form  of ```http://localip:port/```
* *Admin URL*    - The path to access the web interface. Default is admin. ```http://bind-address:bind-port/admin-url```
* *Logging*      - If checked redirect access will be logged to the logfile. Enabled by default.
* *Log File*     - Sets what file to use a logfile. Best to keep it in the same directory as Pyredirector.

## Caveats and things to know

* If listen port is below 1000, you'll need to run as root.
* Local IP defaults to ```127.0.0.1```. Make sure to change this or your local redirects probably won't work.
* Default logfile is ```./redirect.log```.
* The admin site URL is not checked against existing redirects. If you set it it to one, it will override the existing redirect.  
