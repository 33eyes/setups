# Django + Postgres + Railway
  
Created: 2026-10-06  
Updated: 2026-12-02  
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
	    - Both `my_project_folder` and `config` can be named anything in that terminal command, but it's convenient to use the `cofig` name, because that's where the main configuration settings for this Django project will be in.
	    - Alternatively, the terminal command `django-admin startproject my_project` can be used to start a Django project. It does the same thing as the above, except both the `my_project_folder` and the `config` folders will be named `my_project`, and they'll be nested. 
- [ ] **Test the new Django project with a Hello-world page**
	- `cd` into `my_project_folder`
  - [ ] Create a Django app within the new Django project
    - Django apps are like functionality modules that live inside the Django project folder. A Django project can have multiple Django apps. A Django app can be copied into other Django projects.
    - terminal command: `python manage.py startapp my_django_app`
	    - This will create a new folder `my_django_app`, containing the files for the new app.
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
		- command to quit psql: `exit` or `\q`
	- Install the Postgres database connector package `psycopg`
		- terminal command: `pip install "psycopg[binary]"`
			- Note that this shouldn't be installed with just `pip install psycopg`, because that would install the version that's for hacking on psycopg. The binary version is the one that is recommended for most users.
				- Source: https://www.psycopg.org/psycopg3/docs/basic/install.html
			- Also note that `psycopg` is the successor to `psycopg2`, which is no longer supported by some of the powers that be. Also, `psycopg` sometimes goes by the nickname `psycopg3`. 
	- [Things got confusing here and I did some backtracking. I might need to rewrite the steps below a few times, as I work my way through my old notes.]
	- 🤷‍♀️ Set up PostgreSQL connection settings
		- source: https://docs.djangoproject.com/en/6.1/ref/databases/#postgresql-connection-settings
		- https://docs.djangoproject.com/en/6.1/ref/settings/#std-setting-DATABASES
			- this lists the right settings
	- Create a general purpose superuser called `postgres`
		- This will be the user account to use for general Postgres management in this project. For example, use it to connect to this project's Postgres dbs in pgAdmin.
		- terminal command (not from within psql): `createuser -s postgres`
		- Checking that it worked:
			- get back into psql: `psql postgres`
			- from there, list users: `\du`
				- this should list the new `postgres` user
		- Create a password for this user:
			- From psql, run: `\password postgres`
			- To check that it worked, run this command in psql: 
				- `select * from pg_shadow;` 
				- If the password was set successfully, the output of this command will show a hashed entry in the password column for the `postgres` user.
	- Use the `postgres` superuser to create a db for this project
		- Login as the new superuser `postgres`
			- If in psql, quit out of it: `\q`
			- To login to psql as the user `postgres`: `psql -U postgres`
		- Create the db for this project
			- From psql, run:
				- `create database localdev_db;`
					- this creates a database called `localdev_db`
				- show all dbs to see if the db got created: `\l`
					- the new db should show up in the output
	- Create a dedicated user for connecting the Django app to the db for this project
		- terminal command (not from psql): `createuser my_django_user`
			- this creates regular user
		- To check that the user was created, run this command from psql: `\du`
		- Set a password for this user
			- Run from psql: `\password my_django_user`
	-  Give the new dedicated user permissions over the project's db by setting the user as its owner
		- From psql, run: 
			- `alter database localdev_db owner to my_django_user;`
			- to check if it worked, run: `\l`
				- this lists dbs and their owners
	- Connect the Django project to the project database, using the dedicated user  
		- In this step, fill out the `DATABASES` “default” settings in `config/settings.py`
		- follow the Postgres settings example here: https://docs.djangoproject.com/en/6.1/ref/settings/#std-setting-DATABASES
			```
			DATABASES = {
			    "default": {
			        "ENGINE": "django.db.backends.postgresql",
			        "NAME": "localdev_db",
			        "USER": "my_django_user",
			        "PASSWORD": "mypassword",
			        "HOST": "127.0.0.1",
			        "PORT": "5432",
			    }
			}
			```
			- Just update the NAME, USER and PASSWORD values in the above.
- [ ] **Run migrations for the first time**
	- This will create default Django tables
	- terminal command: `python manage.py migrate`
	- To see the tables created by the migration command
		- Terminal commands:
			- Connect to the project db: `psql localdev_db`
			- Then run: `\dt`
				- This should list a bunch of new tables related to auth, admin, migrations, etc.
- [ ] **Access the Django admin panel**
	- Create a Django superuser who can login to the Django Admin interface site:
		- terminal command: `python manage.py createsuperuser`
	- The Django Admin app is active by default in Django settings. To use it:
		- run the local server: `python manage.py runserver` 
		- open the admin page in the browser: [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/).
		- log in with the Django superuser creds we just created
- 


### Per work session
- Activate the virtual env for this project: `workon project_env`
- `cd` into `my_project_folder`
- do coding stuff
- git commit and push your code
- hydrate or something
