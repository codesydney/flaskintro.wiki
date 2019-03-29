# Deploying Web Application to Python Anywhere<br/> 
Courtesy of Albert Molina

## Requirements:<br/>
Python programs – consists of .PY files and other auxiliary or template files. Programs should be tested and running in your desktop<br/> 
GIT Hub account – required to deploy application to PA https://github.com<br/>
Python Anywhere account – web hosting server  https://www.pythonanywhere.com<br/>
## Procedure:<br/>
1.	Clone or copy all your working Python programs in your GITHub repository.<br/>
2.	Login to Python Anywhere.<br/>
3.	From PA environment, click ‘$ Bash’ button from New Console section.<br/>
4.	Just to check your current working directory, enter pwd in the command line (optional).<br/>
5.	Enter this statement in command line, to make Virtual Environment.<br/>
                   mkvirtualenv --python=/usr/bin/python3.7 env37<br/>
6.	Enter this statement in command line, to install Flask<br/>
                   pip install flask<br/>
7.	Copy or clone your Project GIT hub directory using this command
 	git clone https://github.com/MyUsername/FlaskIntro.git <br/>
8.	Go to PA dashboard, then click ‘Web’ from the main menu.<br/>
9.	Click ‘Add a New Web App’ button, ignore the upgrade option, click ‘Next’.<br/>
10.	Select ‘Manual Configuration'. <br/>
11.	Select ‘Python 3.4’ <br/>
12.	Enter this directory location and the main controller file, then click ‘Next’ <br/>
                  /home/MyUsername/flaskintro/app.py<br/>
Note: Your web application is now published live.<br/>
13.	Check the WSGI configuration file, be sure that these statements exist. <br/>

import sys<br/>

project_home = '/home/myUsername/flaskintro'<br/>
if project_home not in sys.path:<br/>
    sys.path = [project_home] + sys.path<br/>

from app import app as application<br/>

14.	Your website is now live, go to your browser to check.<br/>
http://myUsername.pythonanywhere.com<br/>
