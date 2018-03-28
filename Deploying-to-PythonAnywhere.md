Deploying web application to Python Anywhere (PA)
Requirements:
Python programs – consists of .PY files and other auxiliary or template files. Programs should be tested and running in your desktop 
GIT Hub account – required to deploy application to PA https://github.com 
Python Anywhere account – web hosting server  https://www.pythonanywhere.com
Procedure:
1.	Clone or copy all your working Python programs in your GITHub repository.
2.	Login to Python Anywhere.
3.	From PA environment, click ‘$ Bash’ button from New Console section.
4.	Just to check your current working directory, enter pwd in the command line (optional).
5.	Enter this statement in command line, to make Virtual Environment.
mkvirtualenv --python=/usr/bin/python3.4 env
6.	Enter this statement in command line, to install Flask
pip install flask
7.	Copy or clone your Project GIT hub directory using this command
 	git clone https://github.com/MyUsername/FlaskIntro.git 
8.	Go to PA dashboard, then click ‘Web’ from the main menu.
9.	Click ‘Add a New Web App’ button, ignore the upgrade option, click ‘Next’.
10.	Select ‘Flask’ environment, 
11.	Select ‘Python 3.4’ 
12.	Enter this directory location and the main controller file, then click ‘Next’ 
/home/MyUsername/flaskintro/app.py
Note: Your web application is now published live.
13.	Check the WSGI configuration file, be sure that these statements exist. 

import sys

project_home = '/home/myUsername/flaskintro'
if project_home not in sys.path:
    sys.path = [project_home] + sys.path

from app import app as application

14.	Your website is now live, go to your browser to check.
http://myUsername.pythonanywhere.com
