## Load balancing and container orchestration

Both the `tus-client` and `tus-server` are containerized. To make the deployment of the docker containers seamless, we maintained a private docker registry which holds the latest stable images of both tus-server and tus-client.

The private docker registry is hosted on jetsream as a separate instance. 

Following is the high level architecture of the devops infrastructure.

![Architecture](https://github.com/airavata-courses/autobots/blob/master/docs/Devops%20architecture.png)

The containerized tus-server and tus-client are orchestrated using kubernetes platform. The pods in kubernetes interface with the external traffic using a load balancer. The load balancer in this case works as a reverse proxy.
3 replicas of pods are maintained per service. The load balancer is assigned with an external IP address. 

The front end of app can be accessed from http://129.114.16.189:30001/