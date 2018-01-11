# PyRedirector

## What is PyRedirector and why would I want to use it?

PyRedirector is a simple, easy to use, Flask based web app for setting up URL redirects to local and remote servers.  

It is mainly geared toward homelab people, people who run media stacks, and intranet users. I decided to write it to get better at Python and to make it easier to access my media stack services.  

# Installation

## Requirements  

* Python
* Gunicorn
* Flask
* git  

```
pip install gunicorn
pip install flask
```  
## To install and run
```
cd ~
git clone https://github.com/kspillane/pyredirector
cd pyredirector
gunicorn -c guni.conf redirect:app
```  
Access ```http://server-ip:5000/admin``` to access the web interface to change settings, view logs, and add redirects.  
>You can also run PyRedirector by doing ```python redirect.py``` but this is not advised. See [the Flask page(http://flask.pocoo.org/docs/0.12/deploying/)] for more.

# Getting Help

## Issues, Ideas, Requests, and Bugs
Use GitHub's project issue tracker to report issues, bugs, ideas, feature requests, and general support questions that you can't find the answer to in the wiki.

## Usage
See the wiki for information how to use the features of the admin site.  

You can also directly edit ```edirect.ini``` to add redirects and make settings changes. It is generated on first run and it pretty self-explanatory.

## Roadmap and TODO

See the Roadmap wiki page for more information.





