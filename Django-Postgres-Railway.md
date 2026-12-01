# Django + Postgres + Railway
  
Created: 2026-10-06  
Updated: 2026-12-01  
Status: WIP  

A starter setup guide for website development projects using the Django framework with PostgreSQL as the database backend on MacOS, and with deployment to Railway.

## Sources
- https://docs.djangoproject.com/en/6.1/

## Prerequisites
- MacOS
- homebrew
- git + github


## Setup guide
### Once per machine
- [ ] **Install Python and pip**
- [ ] **Install [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/install.html)**
    - terminal command: `pip install virtualenvwrapper`  
    - for creating and managing virtual environments

### Once per project  
- [ ] **Create a new virtual environment for the project**
	- terminal command: `mkvirtualenv project_env`
	- Activate this virtual env whenever working on this project: `workon project_env`
	- All subsequent installs for this project should be done in this virtual env.
- [ ] **Install Django**
	- terminal command: `python -m pip install Django`
- [ ] **Create a new Django project**
	- terminal command: `django-admin startproject config my_project_folder`
		- This will create a `my_project_folder` folder that will contain a `config` folder and `manage.py` at the same level.
	    - Both `my_project` and `config` can be named anything in that terminal command, but it's convenient to use the `cofig` name, because that's where the main configuration settings for this Django project will be in.
	    - Alternatively, the terminal command `django-admin startproject my_project` can be used to start a Django project. It does the same thing as the above, except both the `my_project_folder` and the `config` folders will be named `my_project`, and they'll be nested. 
- [ ] **Test the new Django project with a Hello-world page**
	- `cd` into `my_project_folder`
  - [ ] Create a Django app within the new Django project
    - Django apps are like functionality modules that live inside the Django project folder. A Django project can have multiple Django apps. A Django app can be copied into other Django projects.
    - terminal command: `python manage.py startapp my_django_app`
  - [ ] Write a hello-world view in the new Django app
    - Open for editing `my_django_app/views.py`
    - Add the following to it:
        ```
        from django.http import HttpResponse

        def index(request):
            return HttpResponse("Hello, world!")
        ```
  - [ ] Map that hello-world view to a URL, so that it can be accessed in a browser
    - Create a file `my_django_app/urls.py`
    - Add the following to it:
        ```
        from django.urls import path
        from . import views

        urlpatterns = [
            path("", views.index, name="index"),
        ]
        ```
  - [ ] Configure the root URL configuration in `my_project_folder/config/urls.py` to include the `my_django_app` URLs configuration.
    - Open `my_project_folder/config/urls.py`
    - Add the following to its imports: `from django.urls import include, path`
    - Add this to the `urlpatterns` list: `path("my_django_app/", include("my_django_app.urls")),`
  - [ ] run the local server
    - terminal command: `python manage.py runserver`
  - [ ] open the hello-world page in the broswer
    - go to http://localhost:8000/my_django_app/ 
    - If it shows the hello-world message, then success! 
- [ ] **Set up the git repos for this project**
	- in `my_project_folder`, initialize a local repo
		- terminal command: `git init`
	- go to github and create a remote repo for this project. 
	    - Add a Python gitignore to it during this step, or add it later manually.
	- configure the local repo to point to the remote repo
		 - use ssh. Or don't.
	- to test, do an initial git commit and push to github
- [ ] **Install, set up and connect Postgres**
	- Install Postgres using Homebrew
		- terminal command: `brew install postgresql`
			- this will install the latest stable Postgres, probably.
	- Start Postgres service
		- terminal command: `brew services start postgresql@18`
			- adjust this command to use whatever Postgres version you installed
	- Test the postgres install by connecting to the default db called `postgres`
		- terminal command: `psql postgres`
		- command to quit psql: `exit`
	- Install the Postgres database connector package `psycopg`
		- terminal command: `pip install "psycopg[binary]"`
			- Note that this shouldn't be installed with just `pip install psycopg`, because that would install the version that's for hacking on psycopg. The binary version is the one that is recommended for most users.
				- Source: https://www.psycopg.org/psycopg3/docs/basic/install.html
			- Also note that `psycopg` is the successor to `psycopg2`, which is no longer supported by some of the powers that be. Also, `psycopg` sometimes goes by the nickname `psycopg3`. 
			- 


### Per work session
- Activate the virtual env for this project: `workon project_env`
- `cd` into `my_project_folder`
- do coding stuff
- git commit and push your code
- hydrate or something
