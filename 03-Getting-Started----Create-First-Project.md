# Django

Django is a high-level Python Web framework that provides way to of rapid development and clean, pragmatic design. 

## Project VS App

For one web application one project is created.   A submodule of the project is created as “app” inside the project.
Django definition of “app” is a submodule, you should not confusion and correlate “app” with a separate application.
One web application has many submodules likewise one project has many apps.

## Create project 

You can create a project from command prompt using following command:

`django-admin startproject DjangoProject` 

This above command will create a new directory names

`\DjangoProject`

`\DjangoProject\DjangoProject`

And create manage.py file 

`\DjangoProject\manage.py `

This file used to start your project and server.

## Start project

Go to  \DjangoProject and run following command:

`python  manage.py runserver`

Django server will be started at port number 8000. You can access your newly created application from browser using following url:

`http://localhost:8000`

# Create App

Sub-modules of the project can be created as an “app” in Django. This app can be considered as an independent and reusable module.  

For example, you can create different submodules of your ERP application like Finance, Sales, HR etc.

Apps can be reused in other projects.

Following command can be used to create an app in project:

`python manage.py startapp ORS`

It will create a folder named \ORS in your project root directory.

In order to use this application, you have to make an entry of this newly created module in `\DjangoProject\DjangoProject\settings.py` file.

This file contains an INSTALLED_APPS array in which you have to make entries of created apps.

`INSTALLED_APPS = [`
    `'django.contrib.admin',`
    `'django.contrib.staticfiles',`
    `'ORS',`
    `'ORSAPI',`
`]`
