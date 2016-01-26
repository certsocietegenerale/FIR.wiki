# How To Set Up FIR with Django, Nginx, MySQL (MariaDB) and Gunicorn on CentOS 7

> _Thanks to @ibrahimous for providing this write-up_

Through this tutorial, we'll show you how to install FIR on Centos 7, with nginx as a reverse-proxy, and gunicorn as a wsgi server. As a bonus, this installation will be made offline, which, in our humble opinion, should be the way enterprise tools are run.

And of course, we'll install everything in a virtual environnement.

We'll provide as many details as possible about the (numerous) problems we've met during the process. Don't hesitate to comment and ask about this tutorial.

Let's get to it !

# Dependencies

Hard time.
For a one-shot packages install, see install_fir_requirements.sh at the bottom of this page
For explanations on which packages to install for each component, read further :)

# MariaDB

## Install

    sudo yum -y install mariadb-server mariadb

## Start

    sudo service mariadb start

## Be sure that MySQL/MariaDB starts at boot:

    sudo systemctl enable mariadb

## Check

    yourUser@yourServer:[~]: mysql
    Welcome to the MariaDB monitor.  Commands end with ; or \g.
    Your MariaDB connection id is 2
    Server version: 5.5.44-MariaDB MariaDB Server
    
    Copyright (c) 2000, 2015, Oracle, MariaDB Corporation Ab and others.
    
    Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.
    
    MariaDB [(none)]>

## Configuration

Reference: https://mariadb.com/blog/installing-mariadb-10-centos-7-rhel-7

MariaDB is shipped with a script to harden the system accordingly using a user dialog. It is highly recommended to use this script before creating and populating the databases.
So, launch the following command:

    yourUser@yourServer:[~]: mysql_secure_installation

    NOTE: RUNNING ALL PARTS OF THIS SCRIPT IS RECOMMENDED FOR ALL MariaDB
          SERVERS IN PRODUCTION USE!  PLEASE READ EACH STEP CAREFULLY!

    [...]

    Enter current password for root (enter for none):
    OK, successfully used password, moving on...

    Setting the root password ensures that nobody can log into the MariaDB
    root user without the proper authorisation.

    Set root password? [Y/n] Y
    New password:
    Re-enter new password:
    Password updated successfully!
    Reloading privilege tables..
     ... Success!


    [...]

    Remove anonymous users? [Y/n] Y
     ... Success!

    Normally, root should only be allowed to connect from 'localhost'.  This
    ensures that someone cannot guess at the root password from the network.

    Disallow root login remotely? [Y/n] Y
     ... Success!

    [...]

    Remove test database and access to it? [Y/n] Y
     - Dropping test database...
     ... Success!
     - Removing privileges on test database...
     ... Success!

    Reloading the privilege tables will ensure that all changes made so far
    will take effect immediately.

    Reload privilege tables now? [Y/n] Y
     ... Success!

    Cleaning up...

    All done!  If you've completed all of the above steps, your MariaDB
    installation should now be secure.

    Thanks for using MariaDB!

## Create the database

    MariaDB [(none)]> CREATE DATABASE fir;
    Query OK, 1 row affected (0.00 sec)

    MariaDB [(none)]> CREATE USER 'fir'@'localhost' IDENTIFIED BY 'your_password';
    Query OK, 0 rows affected (0.01 sec)

    MariaDB [(none)]> GRANT USAGE ON *.* TO 'fir'@'localhost';
    Query OK, 0 rows affected (0.00 sec)

=> See http://dev.mysql.com/doc/refman/5.7/en/grant.html for details on the GRANT command

    MariaDB [(none)]> GRANT ALL PRIVILEGES ON `fir`.* TO 'fir'@'localhost';
    Query OK, 0 rows affected (0.00 sec)

=> Did you know that ... backticks allow spaces and other special characters (except for backticks, obviously) in table/column names. They're not strictly necessary but a good idea for safety.

# Python modules

If you were connected to the Internet (which I don't recommand if you're storing proably confidential data about your security investigations in FIR), you would do:
sudo pip install -r requirements.txt
sudo pip install mysql-python

BUT, perhaps you're not. That's where you have to get all the required packages manually (search for instance on your favorite search engine:"pypi <package>").
First of all, install virtualenv, cd into and activate it:

    $ sudo pip install virtualenv
    $ sudo virtualenv env-FIR && sudo chown -R <youruser>:<yourgroup> env-FIR
    $ cd env-FIR && source env-FIR/bin/activate

Before installing more python modules, you've got to install (several) packages.

1 - To avoid having uninspiring errors like:
    src/lxml/lxml.etree.c:8:22: fatal error: pyconfig.h : No such file or directory
... or like:
    src/lxml/etree_defs.h:54:31: fatal error: libxml/xmlversion.h : No such file or directory

    yourUser@yourServer:[~]: sudo yum install libxml2-devel libxslt1-devel libxslt-devel libxml++-devel python-gevent python-devel glib2-devel

2 - To avoid:
    (env-FIR)yourUser@yourServer:[env-FIR]: pip install MySQL-python-1.2.5.zip
    Processing ./MySQL-python-1.2.5.zip
        [...]
        EnvironmentError: mysql_config not found

    yourUser@yourServer:[env-FIR]: sudo yum install mysql-devel

Then, install the following packages (no sudo !), amend versions to the last available by the time :
    $ pip install Django-1.9.1.tar.gz argparse-1.4.0.tar.gz cssselect-master.zip pytz-2015.7.tar.gz six-master.zip \
    flup-1.0.tar.gz gunicorn-19.4.5.tar.gz MySQL-python-1.2.5.zip  pymongo-3.2.tar.gz lxml-3.4.4.tar.gz \
    pyquery-1.2.10.tar.gz python-dateutil-2.4.2.tar.gz

=> for an install script, see install_fir_requirements.sh at the bottom of this page

# Configuring Django

## wsgi.py

The official FIR documentation is fully applicable here. If you can't be bothered to read it, find hereafter what to do :
    $ cp fir/config/production.py.sample fir/config/production.py
    $ cp fir/config/installed_apps.txt.sample fir/config/installed_apps.txt
    $ nano fir/wsgi.py

/!\ Here, we modify the default settings (which is not the case in the official FIR documentation), because we want to avoid specifying it to gunicorn after (you'll see :) ).
So, in fir/wsgi.py change:
    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "fir.settings")
to:
    os.environ.setdefault("DJANGO_SETTINGS_MODULE", "fir.config.production")

## fir/config.production.py

I would only add to the official FIR documentation that if, like I did, you upgraded from Django 1.7 to 1.9, DON'T just copy your old production.py into the new fir/config directory. Perhaps you knew about this TEMPLATES variable that changed between 1.7 and 1.9 ? I didn't. So, you'll have to copy production.py.sample to production.py and modify again this file accordingly to your configuration.

You may then migrate your database modifications and collect your static files:

    (env-FIR)yourUser@yourServer:[env-FIR]: python manage.py migrate --settings fir.config.production
    (env-FIR)yourUser@yourServer:[env-FIR]: ./manage.py collectstatic --settings fir.config.production

And don't forget to add the base data AND the default admin:admin dev:dev credentials:
    (env-FIR)yourUser@yourServer:[env-FIR]: python manage.py loaddata incidents/fixtures/seed_data.json incidents/fixtures/dev_users.json --settings fir.config.production

# Nginx

## Installation

    sudo yum install -y nginx

## Configuration

    yourUser@yourServer:[~]: cd /etc/nginx/
    yourUser@yourServer:[nginx]: sudo mkdir sites-available sites-enabled
    yourUser@yourServer:[nginx]: ls -Rl
    [...]

    ./sites-available:
    total 8
    -rwxr-xr-x. 1 root root 370 14 janv. 16:24 example.com.conf
    -rwxr-xr-x. 1 root root 768 14 janv. 16:35 fir.conf

    ./sites-enabled:
    total 0
    lrwxrwxrwx. 1 root root 43 14 janv. 16:15 example.com.conf -> /etc/nginx/sites-available/example.com.conf
    lrwxrwxrwx. 1 root root 35 14 janv. 16:32 fir.conf -> /etc/nginx/sites-available/fir.conf

And you know what, I'm going to give you my nginx configuration:
    yourUser@yourServer:[nginx]: sudo cat sites-enabled/fir_nginx.conf
    server {
        listen   <your port here, for instance 8000>;
        server_name  localhost;
        location = /favicon.ico { access_log off; log_not_found off; }
        location /static/ {
            root /path/to/your/env/;
        }

    location / {
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_pass http://unix:/path/to/your/env/fir.sock;
        }
    }

    This configurations has nginx create a unix socket fir.sock in /path/to/your/env/. Note the nginx group for this socket. 
        yourUser@yourServer:[~]: ls /path/to/your/env -l
    [...]
    srwxrwxrwx.  1 <user> nginx      0 21 janv. 10:28 fir.sock

## Start

    $ sudo service nginx start

That's it for nginx.

# Gunicorn

Now, we are going to set up a (python) WSGI (http) server.
I have tried almost 2 days long to set up uWSGI (reading: http://uwsgi-docs.readthedocs.org/en/latest/tutorials/Django_and_nginx.html), in vain, and got headache with "502 Bad Gateway" or "403 Forbidden" errors. Which made me decide to try another WSGI solution, which happily drove me to use gunicorn.

## Concept

A bit of explanations.

A web server faces the outside world. It can serve files (HTML, images, CSS, etc) directly from the file system. However, it can’t talk directly to Django applications; it needs something that will run the application, feed it requests from web clients (such as browsers) and return responses.

A Web Server Gateway Interface - WSGI - does this job (WSGI is a Python standard).

Gunicorn 'Green Unicorn' is a Python WSGI HTTP Server for UNIX. Its (own) doc has it that, it is broadly compatible with various web frameworks, simply implemented, light on server resources, and fairly speedy.

Thus, we will set up gunicorn that will serve responses to the web server via the WSGI protocol and through a unix socket. At the end, our complete stack of components will look like this:

the web client <-> the web server (nginx) <-> the socket (fir.sock) <-> gunicorn <-> Django application (FIR)

## Configuration

We are going to configure gunicorn to:
- launch our FIR by using its wsgi.py application file
- use the oscket we specified earlier
- run as a daemon, and as a service

### Configuration file

First, create a gunicorn.service file in the /etc/systemd/system directory, which is used on CentOS 7 to store the services configurations :

    yourUser@yourServer:[~]: sudo nano /etc/systemd/system/gunicorn.service

    [Unit]
    Description=gunicorn daemon
    After=network.target

    [Service]
    User=<your user>
    Group=nginx
    WorkingDirectory=/path/to/your/env
    ExecStart=/path/to/your/env/bin/gunicorn --workers 3 --bind unix:/path/to/your/env/fir.sock fir.wsgi:application

    [Install]
    WantedBy=multi-user.target

### Nginx and gunicorn must be able to talk through fir.sock

/!\ You MUST add the user nginx to the group the user gunicorn is going to be launched with.
/!\ Here: gunicorn is going to be launched with <your user>. <your user> belongs to the group "users". So we're going to add nginx to the "users" group:

    yourUser@yourServer:[~]: sudo usermod -a -G users nginx

### Enable boot start

    yourUser@yourServer:[env-Hello_World]: sudo systemctl start gunicorn
    yourUser@yourServer:[env-Hello_World]: sudo systemctl enable gunicorn
    Created symlink from /etc/systemd/system/multi-user.target.wants/gunicorn.service to /etc/systemd/system/gunicorn.service.

# ENJOY

You should now have something like the following running:

    yourUser@yourServer:[system]: ps aux | grep gunicorn
    yourUser 66680  0.0  0.3 217972 13896 ?        Ss   janv.21   0:51 /path/to/your/envbin/python /path/to/your/envbin/gunicorn --workers 3 --bind unix:/path/to/your/envfir.sock fir.wsgi:application
    yourUser 66685  0.0  1.0 346460 39148 ?        S    janv.21   0:07 /path/to/your/envbin/python /path/to/your/envbin/gunicorn --workers 3 --bind unix:/path/to/your/envfir.sock fir.wsgi:application
    yourUser 66686  0.0  1.0 347252 39908 ?        S    janv.21   0:07 /path/to/your/envbin/python /path/to/your/envbin/gunicorn --workers 3 --bind unix:/path/to/your/envfir.sock fir.wsgi:application
    yourUser 66691  0.0  0.9 345864 38356 ?        S    janv.21   0:06 /path/to/your/envbin/python /path/to/your/envbin/gunicorn --workers 3 --bind unix:/path/to/your/envfir.sock fir.wsgi:application
    yourUser 29341  0.0  0.0 112664   956 pts/0    R+   17:21   0:00 grep --color=auto gunicorn


    yourUser@yourServer:[system]: ps aux | grep nginx
    root      6667  0.0  0.0 109628  2240 ?        Ss   janv.20   0:00 nginx: master process /usr/sbin/nginx
    nginx     6668  0.0  0.0 110016  3352 ?        S    janv.20   0:21 nginx: worker process
    nginx     6669  0.0  0.0 110016  3600 ?        S    janv.20   0:00 nginx: worker process
    yourUser 29407  0.0  0.0 112668   960 pts/0    S+   17:25   0:00 grep --color=auto nginx


    (env-FIR)yourUser@yourServer:[env-FIR]: python manage.py loaddata incidents/fixtures/seed_data.json --settings fir.config.production
    Installed 68 object(s) from 1 fixture(s)

/!\ Note, as previously mentioned, that:

    /path/to/your/env/bin/python /path/to/your/env/bin/gunicorn --workers 3 --bind unix:/path/to/your/env/fir.sock fir.wsgi:application

... does NOT mention ANY configuration file for your wsgi application. Thus, to take into account production.py and not settings.py, you have to configure manage.py differently:

    (env-FIR)yourUser@yourServer:[env-FIR]: cat manage.py
    #!/usr/bin/env python
    [...]
    if __name__ == "__main__":
        #os.environ.setdefault("DJANGO_SETTINGS_MODULE", "fir.settings") #Not cool
        os.environ.setdefault("DJANGO_SETTINGS_MODULE", "fir.config.production") #Cool
    [...]

# References:

The great basis: https://github.com/certsocietegenerale/FIR/wiki/Installation-on-a-production-environment
I had the idea of using gunicorn thanks to: https://openclassrooms.com/courses/developpez-votre-site-web-avec-le-framework-django/deployer-votre-application-en-production
Needed and gorgeous tuto: https://www.digitalocean.com/community/tutorials/how-to-set-up-django-with-postgres-nginx-and-gunicorn-on-centos-7

### install_fir_requirements.sh

```bash
#!/usr/bin/bash

BASE_DIR="<your base dir>"
PACKAGES="Django-1.9.1.tar.gz argparse-1.4.0.tar.gz cssselect-master.zip pytz-2015.7.tar.gz six-master.zip flup-1.0.tar.gz gunicorn-19.4.5.tar.gz \
MySQL-python-1.2.5.zip  pymongo-3.2.tar.gz lxml-3.4.4.tar.gz pyquery-1.2.10.tar.gz python-dateutil-2.4.2.tar.gz"
STR="pip install"

#Install dependencies
echo "Checking system update status..."
sudo yum check-update && sudo yum upgrade

echo "Installing dependencies..."
sudo yum install -y mariadb mariadb-server gettext python-pip python-lxml git nginx \
libxml2-devel libxslt1-devel libxslt-devel libxml++-devel \
python-gevent python-devel glib2-devel mysql-devel phpMyAdmin httpd-devel

for pkg in $PACKAGES; do
	$STR $BASE_DIR/$pkg
done
```