## Django and Venv Installation:

On both web01 and web02:
* Download python pip and devel:
  * `sudo yum install epel-release`
  * `sudo yum install python3`
  * `sudo yum install python-pip`
  * `sudo yum install python-devel`
* Download venv package for Django: `sudo python3 -m pip install virtualenv`
* Create a directory for the django project: `mkdir djangoDir`
* Go to new directory: `cd djangoDir`
* Create a virtual environment: `virtual SEC440_jackenv`
* Activate virtual environment: `source SEC440_jackenv/bin/activate`
* Within the virtual environment, install Django: `sudo yum install python-django`

## Django Configuration:
* Start Django Project: `django-admin startproject SEC440_jackDjangoP1 .`
* Edit the setting.py file for this project: `sudo nano SEC440_jackDjangoP1/SEC440_jackDjangoP1/settings.py`
* Below are links to the settings.py files for web01 and web02, make changes to the "DATABASES" section accordingly:
  *
  *
