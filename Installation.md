# Steps for manual deployment

The code base uses zookeeper and kafka services which needs to be started up before running the application.

## Setting up zookeeper and kafka using docker

clone the repository using 
```sh
$ git clone https://github.com/airavata-courses/autobots.git
$ git checkout master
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
