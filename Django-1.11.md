Features
========

Libraries
---------

Includes a requirements.txt with libraries that promote Django best practices, such as:

* [Django storages](http://django-storages.readthedocs.org/en/latest/), for support with many file storage backends.
* [Fabric](http://docs.fabfile.org/en/1.6/), for easy deployments.
* [Statictastic](https://github.com/lionheart/django-statictastic), for an easy way to sync static media to your storage backends.

Deployment
----------

Included is a Fabric file that assumes you use your SSH configuration file to
manage your SSH keys.

Configuration
-------------

Baked in gunicorn, nginx, and supervisor configurations.

Get started
-----------

To start a new Django project called `project_name`, run the following.

    django-admin.py startproject -e md,ngx,ini,conf,sh,Procfile.dev,Procfile --template=https://github.com/lionheart/django-template/archive/django-1.11.zip project_name