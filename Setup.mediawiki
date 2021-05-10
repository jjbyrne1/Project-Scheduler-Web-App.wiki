1. Install python on your machine
    1. We are using Python version 3.7.3
    2. https://www.python.org/downloads/release/python-373/

2. Download and set up PyCharm

3. Clone repository in the IDE by running 'git clone https://github.com/jjbyrne1/Project-Scheduler-Web-App.git'

4. Creating and activating a virtual environment
    1. Change Directory (CD) into ../Project-Scheduler-Web-App/pswa_django
    2. Once in pswa_django directory, run 'pip install virtualenv'
    1. Create a virtual environment by running 'virtualenv -p python venv'


4. Activate the virtual environment
    1. Start a git bash session by using the command `bash`
    2. Run the command `source` with script `activate` which lives in the virtual environment
        1. On Windows it will be at `source <PATH_TO_VENV>/venv/Scripts/activate`
        2.On Linux(MAC?) it will be at `source <PATH_TO_VENV>/venv/bin/activate`
    3. Now `(venv)` should appear above the prompt

5. Download and install Postgres
    1. https://www.postgresql.org/download/
    2. Use the default settings and no additional dependencies.
    3. Make sure to write down the following information you define during the installation process
        1. Database name
        2. Username
        3. Password
        4. Port number

6. Install the python dependencies
    1. YOU MUST ACTIVATE THE VIRTUAL ENVIRONMENT BEFORE STARTING THIS STEP
    2. Install rcssmin (we've had issues installing this with the rest in requirements, just do it manually)
        1. `pip install rcssmin==1.0.6 //--install-option="--without-c-extentions"`
    3. Install the rest of the dependencies in requirements.txt
        1. `pip3 install -r requirements.txt`
    4. `pip install python-dotenv`

7. Create an env folder inside the 'student-portal-app/student-portal-django' directory
    1. This is where we will store environment variables/secrets
    2. This folder will not be pushed to the git repo
    3. Example: `~/Project-Scheduler-Web-App/venv`

8. Inside of the new `student-portal-django/env` folder create a file named `.env-studentportal`


9. Generate a Django secret key
    1. Go to https://miniwebtool.com/django-secret-key-generator and keep track of it for the next step

10. Put inside of this file the following:
***
`SERVER_NAME=local

SECRET_KEY=<DJANGO_SECRET_KEY> `the secret you created in step 11`

BASE_GIT_DIR=<PATH_TO_REPO> `the filepath to where the repo is stored EX: ~/flowcharts/student-portal-app`
STATIC_ROOT=<PATH_TO_STATIC_ROOT_FOLDER>

DEBUG=True

DB_ENGINE=django.db.backends.postgresql_psycopg2

DB_NAME=<DATABASE_NAME> `saved from step 5`

DB_USER=<USERNAME> `saved from step 5`

DB_PASSWORD=<PASSWORD> `saved from step 5`

DB_HOST=127.0.0.1

DB_PORT=<PORT> `saved from step 5` `

***
