# **GraphSpace**

GraphSpace is running at http://graphspace.org

GraphSpace has three dummy users:

1. Username: user1@example.com Password: user1
2. Username: user2@example.com Password: user2
3. Username: user3@example.com Password: user3

# **Requirements**
Please install the following packages or make sure they are already installed. 

1. [Python v2.7.10](https://www.python.org/downloads/release/python-2710/)
2. [PostgreSQL](https://github.com/Murali-group/GraphSpace/wiki/PostgreSQL-Installation)
3. [virtualenv](https://virtualenv.pypa.io/en/stable/installation/)
4. node.js
4. [bower](https://bower.io/)
5. [ElasticSearch](https://www.elastic.co/guide/en/elasticsearch/reference/current/windows.html)

# **Running GraphSpace locally**
In order to run GraphSpace, please install postgreSQL and both the Python runtime and development environments. We have tested GraphSpace with Python v2.7.10 and postgreSQL v9.6.2. GraphSpace does not support Python v3. GraphSpace performs best on either Mozilla Firefox or Google Chrome browsers. The following steps describe how to install Python packages required by GraphSpace, download the GraphSpace code, and set up and start the server. The following instructions should apply to computers running Windows Operating System. The current build instructions has been tested on Windows 10.

1. Make sure ElasticSearch service is running : [Running ElasticSearch as a service on Windows](https://www.elastic.co/guide/en/elasticsearch/reference/2.3/setup-service-win.html)
2. [Install Bower](https://bower.io/)
3. Download the GraphSpace code by running `git clone https://github.com/Murali-group/GraphSpace.git` or by downloading the latest release: https://github.com/Murali-group/GraphSpace/releases.
4. In `/graphspace/settings/local.py` file, change the postgres user credentials:
```
DATABASES = {
     'default': {
         'ENGINE': 'django.db.backends.postgresql_psycopg2',
         'NAME': <database name>,
         'USER': <user name>,
         'PASSWORD': <password (if any)>,
         'HOST': 'localhost',
         'PORT': '5432'
     }
 }
 ```

5. Visit the GraphSpace directory: `cd GraphSpace`
6. Create a virtual environment for the project: `virtualenv venv`
7. Start using the virtual environment by typing the following command in cmd Prompt: `venv\Scripts\activate`
8. Run the following commands in the Command prompt (cmd) or the Windows PowerShell:
* `pip install django==1.9.7`
* `pip install urllib3`
* `pip install psycopg2`
* `pip install networkx`
* `Pip install bcrypt`
* `pip install django-analytical`
* `pip install python-dateutil`
* `python setup.py install`
* `python manage.py migrate --settings=graphspace.settings.local`
* `bower install`
9. Finally, start the GraphSpace server: `python manage.py runserver --settings=graphspace.settings.local`
10. Visit `http://localhost:8080` and enjoy using GraphSpace!
# **Documentation**
GraphSpace has extensive documentation on the [user interface](http://docs.graphspace.org/en/latest/Quick_Tour_of_GraphSpace.html#welcome-screen), the [REST API](http://docs.graphspace.org/en/latest/Programmers_Guide.html#graphspace-rest-api) and a [Python package for programmatic interaction](http://manual.graphspace.org/projects/graphspace-python/en/latest/tutorial/index.html).
# **Contributing**
Feel free to fork and send us pull requests. Here are the [guidelines for contribution](https://github.com/Murali-group/GraphSpace/blob/master/CONTRIBUTING.md) in GraphSpace.
