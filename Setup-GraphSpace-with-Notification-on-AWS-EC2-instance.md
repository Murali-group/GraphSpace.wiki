This page gives the step-by-step guide to installing all the tools required to run GraphSpace with notification support. Continue with these steps after completely setting up GraphSpace from branch [e#264](https://github.com/melvin15may/GraphSpace/tree/e%23264).

### Setup Apache Kafka
1. Install [openjdk8](https://askubuntu.com/questions/464755/how-to-install-openjdk-8-on-14-04-lts) (do not install openjdk9, causes [Kafka Unrecognized VM option 'PrintGCDateStamps'](https://stackoverflow.com/questions/36970622/kafka-unrecognized-vm-option-printgcdatestamps) error)
2. Install Apache Kafka, follow the steps given [here](https://www.digitalocean.com/community/tutorials/how-to-install-apache-kafka-on-ubuntu-14-04). Use [Kafka v10.2.1](http://ftp.cixug.es/apache/kafka/0.10.2.1/kafka_2.12-0.10.2.1.tgz)

_Note: If the main memory space is not sufficient, the JVM will throw an insufficient memory error. To solve this, follow the step given [here](https://stackoverflow.com/questions/34966739/kafka-failed-to-map-1073741824-bytes-for-committing-reserved-memory)._

### Install librdkafka
Confluent-kafka runs as a wrapper around this C library. To install, follow these steps:
```
curl -L https://github.com/edenhill/librdkafka/archive/v0.9.5-RC1.tar.gz | tar xzf -
cd librdkafka-0.9.5-RC1/
./configure --prefix=/usr
make -j
sudo make install
```
_[More info](https://github.com/confluentinc/confluent-kafka-python/issues/45)_

### Setup Redis

1. Follow the steps given [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-redis-on-ubuntu-16-04) to install Redis.
2. Install celery redis adapter: `pip install celery[redis]`

_Note: An error on starting Redis server is [MISCONF](https://stackoverflow.com/questions/19581059/misconf-redis-is-configured-to-save-rdb-snapshots) error. Solution [here](https://stackoverflow.com/a/19673424)._

### Setup Supervisor: A Process Control System

[Supervisor](http://supervisord.org/) is a client/server system that allows its users to monitor and control a number of processes on UNIX-like operating systems. 
1. Install Supervisor: `sudo apt install supervisor`
2. Create a `gunicorn_start` in the GraphSpace directory with the following content:

   ```
   #!/bin/bash

   NAME="graphspace"                                      # Name of the application
   DJANGODIR=/home/ubuntu/GraphSpace                      # Django project directory
   USER=ubuntu                                            # the user to run as
   NUM_WORKERS=1                                          # how many worker processes should Gunicorn spawn
   DJANGO_SETTINGS_MODULE=graphspace.settings.local       # which settings file should Django use
   DJANGO_WSGI_MODULE=graphspace.wsgi                     # WSGI module name

   echo "Starting $NAME as `whoami`"


   # Activate the virtual environment
   cd $DJANGODIR
   source ../bin/activate
   export DJANGO_SETTINGS_MODULE=$DJANGO_SETTINGS_MODULE
   export PYTHONPATH=$DJANGODIR:$PYTHONPATH

   # Start your Django Unicorn
   # Programs meant to be run under supervisor should not daemonize themselves (do not use --daemon)
   exec gunicorn ${DJANGO_WSGI_MODULE}:application \
   --name $NAME \
   --workers $NUM_WORKERS \
   --user=$USER  \
   --log-level=debug \
   --log-file=-
   ```
3. When Supervisor is installed you can give it programs to start and watch by creating configuration files in the `/etc/supervisor/conf.d` directory. For the GraphSpace app and celery worker we’ll create a file named `/etc/supervisor/conf.d/graphspace.conf` with the following content:

   ```
   [program:graphspace]
   command = sh /home/ubuntu/GraphSpace/gunicorn_start                    
   user = ubuntu                                  
   stdout_logfile = /home/ubuntu/GraphSpace/logs/gunicorn_supervisor.log   
   redirect_stderr = true                                             
   environment=LANG=en_US.UTF-8,LC_ALL=en_US.UTF-8
   priority=4
   
   [program:graphspace-celery]
   command=celery -A graphspace worker -l info
   directory=/home/ubuntu/GraphSpace
   user=ubuntu
   numprocs=1
   stdout_logfile=/home/ubuntu/GraphSpace/logs/celery-worker.log
   stderr_logfile=/home/ubuntu/GraphSpace/logs/celery-worker.log
   autostart=true
   autorestart=true
   startsecs=10
   ```
4. Create `/logs/celery-worker.log` in the GraphSpace directory
5. Update settings and run supervisord:
   ```
   sudo supervisorctl reread
   sudo supervisorctl update
   sudo supervisorctl restart all
   ```

_[More info](http://michal.karzynski.pl/blog/2014/05/18/setting-up-an-asynchronous-task-queue-for-django-using-celery-redis/)_ 

### Setup Nginx

Follow [these steps](https://www.packtpub.com/books/content/how-deploy-simple-django-app-using-aws) to run Django in AWS. 