For the demo, we have considered the time limit for the tus server response time to be 1 sec
## Setting up tester

clone the repository using 
```sh
$ git clone https://github.com/airavata-courses/autobots.git
$ git checkout tester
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
To start the tester 
### To start the kafka producer
```sh
python tester.py $arg1 $arg2
```
where arg1 is number of requests to be made and arg2 is number of processes to be run in parallel

### Sample run
```sh
python tester.py 1000 100
```
You should able to see something similar like 
```
100 96 4
100 92 8
100 96 4
100 96 4
100 100 0
100 98 2
100 97 3
100 94 6
100 96 4
100 97 3
```
where first column represents the number of requests in parallel, second column represents the total number of successful requests to the tus server and third column represents the number of failed requests to the tus server





