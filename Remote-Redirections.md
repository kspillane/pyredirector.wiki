## Remote Redirections

Remote redirections allow you to redirect to services running on any arbitrary machine.
Redirections are given in the format of ```url```

This page allows you to setup the path and the URL to redirect to.

## Example and Usage

Suppose you are running PyRedirector on a NAS as in the example on the local redirections wiki page. In addition you also have a router with a webui at ```http://192.168.2.1/``` and portainer running on your docker box at ```http://192.168.2.100:9000```.

You can setup a remote redirect with a path named ```router``` and url ```http://192.168.2.1```. Set up another remote redirect with path ```portainer``` and url ```http://192.168.2.100:9000/```

Now you can access your services at the following locations:
>Router      ```http://192.168.2.50/router --> http://192.168.2.1/```  
>Portainer          ```http://192.168.2.50/portainer --> http://192.168.2.100:9000/```
>PyRedirector  ```http://192.168.2.50/admin```

### Caveats and things to know

* Make sure paths are just alphanumerics, special characters will cause problems.
* There is no data validation on the inputs, so make sure you type it the way you want it.
* URLs can be **any** valid URL that your browser has a handler for (eg http, https, ftp, smb, etc.)
*If your browser doesn't have a handler for it, it wont work!
* Trailing slashes are not required. The URL is sent back as a redirect to as entered.

