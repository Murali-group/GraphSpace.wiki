This page gives the step-by-step guide to installing all the tools required to run GraphSpace with notification support. Continue with these steps after completely setting up GraphSpace from branch [e#264](https://github.com/melvin15may/GraphSpace/tree/e%23264).

### Setup Redis
Follow the steps given [here](
https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-redis-on-ubuntu-16-04) to install Redis.

_Note: An error on starting Redis server is [MISCONF](https://stackoverflow.com/questions/19581059/misconf-redis-is-configured-to-save-rdb-snapshots) error. Solution [here](https://stackoverflow.com/questions/19581059/misconf-redis-is-configured-to-save-rdb-snapshots/19673424#19673424)._

### Setup Apache Kafka
1. Install [openjdk8](https://askubuntu.com/questions/464755/how-to-install-openjdk-8-on-14-04-lts) (do not install openjdk9, causes [Kafka Unrecognized VM option 'PrintGCDateStamps'](https://stackoverflow.com/questions/36970622/kafka-unrecognized-vm-option-printgcdatestamps) error)
2. Install Apache Kafka, follow the steps given [here](https://www.digitalocean.com/community/tutorials/how-to-install-apache-kafka-on-ubuntu-14-04). Use [Kafka v10.2.1](http://ftp.cixug.es/apache/kafka/0.10.2.1/kafka_2.12-0.10.2.1.tgz)

_Note: If the main memory space is not sufficient, the JVM will throw an insufficient memory error. To solve this, follow the step given [here](https://stackoverflow.com/questions/34966739/kafka-failed-to-map-1073741824-bytes-for-committing-reserved-memory)._

### Setup Supervisor: A Process Control System

[Supervisor](http://supervisord.org/) is a client/server system that allows its users to monitor and control a number of processes on UNIX-like operating systems. 
1. Install Supervisor: `sudo apt install supervisor`
2. Update location of graphspace directory (`GRAPHSPACE`) in `runworker` and `daphne` file.
3. When Supervisor is installed you can give it programs to start and watch by creating configuration files in the `/etc/supervisor/conf.d` directory. For Daphne and workers we’ll create a file named `/etc/supervisor/conf.d/graphspace.conf` with the following content, after replacing `path_to_GraphSpace` with the name of the directory where you downloaded GraphSpace, `path_to_kafka` with the name of the directory where you downloaded Kafka and `user_name` with the name of the current user:

   ```
   [program:daphne_graphspace]
   command=sh /path_to_GraphSpace/daphne
   user = user_name
   stdout_logfile = /path_to_GraphSpace/logs/daphne.log
   redirect_stderr = true
   environment=LANG=en_US.UTF-8,LC_ALL=en_US.UTF-8,PYTHON_EGG_CACHE="/home/melvin15may/GraphSpace/python-eggs"
   priority=2

   [program:runworker_daphne_graphspace]
   command=sh /path_to_GraphSpace/runworker
   process_name=%(process_num)s
   numprocs = 2
   user = user_name
   stdout_logfile = /path_to_GraphSpace/logs/runworker.log
   redirect_stderr = true
   environment=LANG=en_US.UTF-8,LC_ALL=en_US.UTF-8,PYTHON_EGG_CACHE="/home/melvin15may/GraphSpace/python-eggs"
   priority=3

   [program:kafka_graphspace]
   command=/path_to_kafka/bin/kafka-server-start.sh /path_to/kafka/config/server.properties
   user = user_name
   stdout_logfile = /path_to_GraphSpace/logs/kafka.log
   redirect_stderr = true
   environment=LANG=en_US.UTF-8,LC_ALL=en_US.UTF-8
   priority=1
   ```
4. Update settings and run supervisord:
   ```
   sudo supervisorctl reread
   sudo supervisorctl update
   sudo supervisorctl restart all
   ```

### Update Apache server configuration

1. Run the following cmd: ``` a2enmod rewrite ```, ``` a2enmod proxy ``` and ``` a2enmod proxy_wstunnel ```
2. Inside the `/path_to/apache2/sites-enabled/000-default.conf`, copy and paste following lines inside ``` <VirtualHost *:80> </VirtualHost> ```
    ```
    RewriteEngine on
    RewriteCond %{HTTP:UPGRADE} ^WebSocket$ [NC,OR]
    RewriteCond %{HTTP:CONNECTION} ^Upgrade$ [NC]
    RewriteRule .* ws://127.0.0.1:9099%{REQUEST_URI} [P,QSA,L]
    ```
3. Restart the apache server. On a computer running Ubuntu, the command is `sudo service apache2 restart`