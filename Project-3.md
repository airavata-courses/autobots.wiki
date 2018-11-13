## Load balancing and container orchestration

Both the `tus-client` and `tus-server` are containerized. To make the deployment of the docker containers seamless, we maintained a private docker registry which holds the latest stable images of both tus-server and tus-client.

The private docker registry is hosted on jetsream as a separate instance. 

Following is the high level architecture of the devops infrastructure.

![Architecture](https://github.com/airavata-courses/autobots/blob/master/docs/Devops%20architecture.png)

The containerized tus-server and tus-client are orchestrated using kubernetes platform. The pods in kubernetes interface with the external traffic using a load balancer. The load balancer in this case works as a reverse proxy.
3 replicas of pods are maintained per service. The load balancer is assigned with an external IP address. 

The front end of app can be accessed from http://129.114.16.189:30001/

### State of the pods after deployment
Each service has a replication factor of 3 
![Pods](https://github.com/airavata-courses/autobots/blob/master/docs/pods.png)

### State of the service after deployment
Each service has a load balancer assigned with an external IP to route the traffic to the respective pod
![Pods](https://github.com/airavata-courses/autobots/blob/master/docs/services.png)


### State of the deployment service after deployment
The deployment service ensures that the exact number of replicas run all the times, if a particular pod goes down, the deployment service tries to spin up a new pod using the container image
![Pods](https://github.com/airavata-courses/autobots/blob/master/docs/deployments.png)

### Rollout of updates to services with zero downtime.
Kubernetes provides mechanism for rollout of services with zero down time. This is achieved by spinning up new pods for a particular service and when the new services come back up the old containers with obsolete images are terminated. Following is the state of the client service when the deployment is happening

![Client rollout](https://github.com/airavata-courses/autobots/blob/master/docs/client_rollout.png)

We can see that total of 5 pods are present for `tus-client` which is supposed to have 3 replicas. The load balancer routes the traffic to the active pods with old image and switches to the pods with new image once the entire deployment is completed.

Following is the state of the pods after the rollout.
![After rollout](https://github.com/airavata-courses/autobots/blob/master/docs/after_patch_client.png)

All the 3 pods are running with latest image.

Similarly for the `tus-server` following is the state of the pods during rollout

![Server during rollout](https://github.com/airavata-courses/autobots/blob/master/docs/server_rollout.png)
 
State of the pods after the rollout
![After rollout](https://github.com/airavata-courses/autobots/blob/master/docs/after_patch_server.png)

### Docker private registry

The docker private registry is hosted on Jetstream
#### tus client docker image resoure

The image can be pulled using

`docker pull js-169-230.jetstream-cloud.org:5000/tus-client:1.0`

#### tus server docker image resource
The tus server image can be pulled using 

`docker pull js-169-230.jetstream-cloud.org:5000/tus-server:1.0`

## Monitoring infra
Kubernetes does provide API access and also a dashboard to monitor the state of the deployments and pods

Following is the state of deployment and cluster

![Overview of the cluster](https://github.com/airavata-courses/autobots/blob/master/docs/kubernetes-cluster-overview.png)

### State of the pods in deployment
![Deployment health](https://github.com/airavata-courses/autobots/blob/master/docs/deployment-dashboard-pods.png)
