## Installing latest django on Ubuntu 18.04 LTS
* https://docs.djangoproject.com/en/3.0/intro/tutorial01/
* https://www.digitalocean.com/community/tutorials/how-to-install-the-django-web-framework-on-ubuntu-18-04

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

ALLOWED_HOSTS = [ "192.168.56.104" ]

$ python3 manage.py runserver
$ python3 manage.py runserver 0:8000
$ curl http://localhost:8000

we’ll create our poll app right next to your manage.py file so that it can
be imported as its own top-level module, rather than a submodule of mysite.

$ cd; cd mysite
$ python3 manage.py startapp polls

polls/
    __init__.py
    admin.py
    apps.py
    migrations/
        __init__.py
    models.py
    tests.py
    views.py

Create the following files:
---
$ cat polls/views.py
from django.shortcuts import render

# Create your views here.

from django.http import HttpResponse


def index(request):
    return HttpResponse("Hello, world. You're at the polls index.")
---
$ cat polls/urls.py
from django.urls import path

from . import views

urlpatterns = [
    path('', views.index, name='index'),
]
---
$ cat mysite/urls.py
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('polls/', include('polls.urls')),
    path('admin/', admin.site.urls),
]
---



```