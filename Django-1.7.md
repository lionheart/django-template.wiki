Features
========

Libraries
---------

Includes a requirements.txt with libraries that promote Django best practices, such as:

* [South](http://south.readthedocs.org/en/latest/), for database migrations.
* [Django storages](http://django-storages.readthedocs.org/en/latest/), for support with many file storage backends.
* [Fabric](http://docs.fabfile.org/en/1.6/), for easy deployments.
* [Django Devserver](https://github.com/dcramer/django-devserver), for a great replacement to the built in Django runserver command.
* [Django Debug Toolbar](https://github.com/django-debug-toolbar/django-debug-toolbar), for an easy to use toolbar with fantastic profiling information.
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

    django-admin.py startproject -e md,ngx,ini,conf --template=https://github.com/lionheart/django-template/archive/django-1.6.zip project_name