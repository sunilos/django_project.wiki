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

