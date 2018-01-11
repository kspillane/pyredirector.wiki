## Local Redirections

Local redirections allow you to redirect to services running on the same machine as PyRedirector.
Redirections are given in the format of 
>```http://local-ip:port/path```

This page allows you to setup the port and the path.

## Example and Usage

Suppose you are running a NAS with an IP of 192.168.2.50 with Plex, ownCloud, and PyRedirector on it. Plex's web interface would be at ```http://192.168.2.50:32400/web``` ownCloud defaults to ```http://192.168.2.50/``` and PyRedirector defaults to ```http://192.168.2.50:5000/admin```  

You can setup a local redirect with a path named ```plex``` and port ```32400```. Then you could change ownCloud to run on port 16650 (arbitrary), and setup a local redirect with a path named ```owncloud``` and a port of ```16650```. Then you could change PyRedirector to listen on port ```80``` in the default settings.  


Now you can access your services at the following locations:

>ownCloud      ```http://192.168.2.50/owncloud --> http://192.168.2.50:16650/```
>
>Plex          ```http://192.168.2.50/plex     --> http://192.168.2.50:32400/```
>
>PyRedirector  ```http://192.168.2.50/admin```

### Caveats and things to know

* Make sure you change the local ip address on the default settings page.
* Make sure paths are just alphanumerics, special characters will cause problems.
* There is no data validation on the inputs, so make sure you type it the way you want it.  


