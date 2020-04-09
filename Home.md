## Install AGP on Ubuntu 18.04 Server
```
install Ubuntu 18.04 server
create agp user/group

apt install python3-pip python3-venv apache2 openjdk-8-jdk
pip3 install Django==2.2.7

export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-amd64
cd /opt
wget https://archive.apache.org/dist/lucene/solr/8.3.1/solr-8.3.1.tgz
tar xzf solr-8.3.1.tgz solr-8.3.1/bin/install_solr_service.sh --strip-components=2
bash ./install_solr_service.sh solr-8.3.1.tgz

apt install postgresql python-psycopg2 libpq-dev

Modify /usr/local/lib/python3.6/dist-packages/django/forms/boundfield.py
Comment out line 93

93c93
<             #renderer=self.form.renderer,
---
>             renderer=self.form.renderer,

Modify /usr/local/lib/python3.6/dist-packages/cache_utils/utils.py   <-- does not exist

Copy agp app to `/var/www/html`
su - agp
cd /var/www/html/AGP
pip3 install -r requirements.txt

```


## Test on Ubuntu 16.04 Server on Virtualbox
* create VM 1gb/15gb/NAT and Host-only interface
* install o/s (include OpenSSH server so you can ssh into vm)
* `hostnamectl set-hostname FQDN` and is resolvable in DNS or `/etc/hosts`
* in `000-default.conf` add `ServerName FQDN`
* create user "agp"
* apt update
```
auto enp0s8
iface enp0s8 inet static
	address 192.168.56.101
	netmask 255.255.255.0
```
* scp AGP.tar.gz host:/tmp
* run `install.sh`

## Installing on Ubuntu 18.04 LTS Server
* https://ubuntu.com/download/server/thank-you?version=18.04.4&architecture=amd64
```
make sure host resolves on DNS
create /srv partition ?

groupadd agp
useradd -c "AGP User" -d /home/agp -m agp

cd /usr/local/src
git clone to /usr/local/src/InstallAGP
vi InstallAGP/install.sh -> edit email addr

chmod 700 InstallAGP/install.sh
InstallAGP/install.sh
```

## Install Django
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

ALLOWED_HOSTS = [ "192.168.56.104" ]    <-- IP of django server

$ python3 manage.py runserver
$ python3 manage.py runserver 0:8000
$ curl http://localhost:8000

```

## Apache
Django app can run on its own but don't use `runserver` for a real site.
Use Apache and mod_wsgi to get Django into production.


### Apache with mod_wsgi
* https://tecadmin.net/install-apache-mod-wsgi-on-ubuntu-18-04-bionic/
* https://docs.djangoproject.com/en/3.0/topics/install/
* https://docs.djangoproject.com/en/3.0/howto/deployment/wsgi/modwsgi/
* `mod_wsgi` operates in one of two modes: **embedded mode** or **daemon mode**.
  * In embedded mode, mod_wsgi is similar to mod_perl – it embeds Python within Apache and loads Python code into memory when the server starts. Code stays in memory throughout the life of an Apache process, which leads to significant performance gains over other server arrangements.
  * In daemon mode, mod_wsgi spawns an independent daemon process that handles requests. The daemon process can run as a different user than the Web server, possibly leading to improved security. The daemon process can be restarted without restarting the entire Apache Web server, possibly making refreshing your codebase more seamless.

```
$ sudo apt install apache2 apache2-utils ssl-cert 
$ sudo apt-get install libapache2-mod-wsgi
$ sudo systemctl restart apache2
$ sudo systemctl enable apache2

Verify http://192.168.56.104/

$ sudo vi /var/www/html/wsgi_test_script.py
def application(environ,start_response):
    status = '200 OK'
    html = '<html>\n' \
           '<body>\n' \
           ' Hooray, mod_wsgi is working\n' \
           '</body>\n' \
           '</html>\n'
    response_header = [('Content-type','text/html')]
    start_response(status,response_header)
    return [html]

$ sudo vi /etc/apache2/conf-available/mod-wsgi.conf
WSGIScriptAlias /test_wsgi /var/www/html/wsgi_test_script.py

$ sudo a2enconf mod-wsgi
$ sudo systemctl restart apache2

$ sudo tail -f /var/log/apache2/access.log 

Access http://192.168.56.104/test_wsgi
```

