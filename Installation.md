# Steps for manual deployment

The code base uses zookeeper and kafka services which needs to be started up before running the application.

## Setting up zookeeper and kafka using docker

clone the repository using 
```sh
$ git clone https://github.com/airavata-courses/autobots.git
$ git checkout develop
```

Make sure docker and docker-compose is already set up in the local machine. This project currently assumes that is there is an existing docker environment and docker-compose already present in the target machine. Once the installation is done, execute the following command to trigger the following command.

```sh
$ docker-compose up -d
```

You should be able to see the following output if all the services are up.
```sh
Starting zookeeper ... done
Starting broker    ... done
Creating schema-registry ... done
Creating rest-proxy      ... done
Creating connect         ... done
Creating ksql-server     ... done
Creating ksql-cli        ... done
Creating control-center  ... done
Creating ksql-datagen    ... done
```
## Creating topic
Once the docker setup is done, we need to create a topic from container using

```sh
$ docker-compose exec broker kafka-topics --create --zookeeper zookeeper:2181 --replication-factor 1 --partitions 1 --topic trump
```
Since all the containers are invoked by aliases, please make sure to add following lines in `/etc/hosts` file

```
127.0.0.1 kafka
127.0.0.1 broker
127.0.0.1 zookeeper
```


## Configuring and building Node application.

Assumptions :- Node JS and NPM(node package manager should installed on the host/local system).
### To build the application
```sh
$ cd ui/
$ npm install 
```
You should be able to see the following.
```sh
+ dependencies@0.0.1
added 192 packages in 5.296s
```
### To start the application 
```
npm start
```
You should be able to see the following.
Note :- make sure no application is running on port 5000.
```sh
> streaming@1.0.0 start /Users/gowthamkannan/AiravataProjects/airavata/autobots/ui
> node app.js
Express server listening on port:5000
```
## Configuring kafka producer script
### To go to the kafka producer directory
```sh
cd backend/twitter_feed_microservice/
```
Its always better to create a virtualenv and then execute the producer script
### To create a virtualenv 
```sh
virtualenv --no-site-packages env 
```
### To install all the necessary packages
```sh
source env/bin/activate
pip install -r requirements.txt
```
To get the config credentials for twitter API, please contact us.
### To start the kafka producer
```sh
python twitter_data_producer.py
```
You should able to see something similar like 
```sh
Starting the kafka producer
```
Now the live demo can be seen on http://localhost:5000/

Note :- The application works only on firefox and google chrome.






