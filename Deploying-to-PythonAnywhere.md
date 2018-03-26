1. mkvirtualenv --python=/usr/bin/python3.4 env
2. pip install flask
3. git clone <git repository>
4. Go to web, add env
5. Edit wsgi (remove hello_world stuff, in flask section, uncomment 'import sys', edit path to point to your project, uncomment if path and from app import...
6. reload project and check if working ok  
