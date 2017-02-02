Welcome to the BasicDjango wiki!

creat virtual env
virtualenv ll_env

activating virtualenv ll_env 
ll_env\Scripts\activate

deactivating virtualenv
deactivate


start new project

python C:\Users\nare2703\Desktop\Naresh\RS\Python\learning_log\ll_env\Scripts\django-admin.py startproject learning_log   .

python manage.py startapp learning_logs

python manage.py migrate
#first time db creation in django 

python manage.py runserver


python manage.py makemigrations learning_logs # creates migration files
python manage.py migrate # create migration