## Installing latest django on Ubuntu 18.04 LTS
* https://docs.djangoproject.com/en/3.0/intro/tutorial01/
* https://www.digitalocean.com/community/tutorials/how-to-install-the-django-web-framework-on-ubuntu-18-04

## Install Django
```
$ sudo apt update
$ sudo apt install -y python3-pip python3-dev libpq-dev
$ sudo apt install python3-django
$ django-admin --version
$ cd
$ django-admin startproject mysite
$ cd mysite

Note: Put your code in some directory outside of the document root (/var/www/html).

mysite/
    manage.py
    mysite/
        __init__.py
        settings.py
        urls.py
        asgi.py
        wsgi.py

manage.py: A command-line utility that lets you interact with
  this Django project in various ways. 

mysite/__init__.py: An empty file that tells Python that this directory
  should be considered a Python package.

mysite/settings.py: Settings/configuration for this Django project.

mysite/urls.py: The URL declarations for this Django project;
  a “table of contents” of your Django-powered site.

mysite/asgi.py: An entry-point for ASGI-compatible web servers to
  serve your project.

mysite/wsgi.py: An entry-point for WSGI-compatible web servers to
  serve your project.
---
Edit mysite/settings.py :

ALLOWED_HOSTS = [ "192.168.56.104" ]    <-- IP of django server

$ python3 manage.py runserver
$ python3 manage.py runserver 0:8000
$ curl http://localhost:8000

```

## Apache
Django app can run on its own but don't use `runserver` for a real site.
Use Apache and mod_wsgi to get Django into production.
* https://docs.djangoproject.com/en/3.0/howto/deployment/wsgi/modwsgi/
