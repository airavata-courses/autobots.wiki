## Sharing storage across pods in a kubernetes deployment

### Problem motivation
* One of the main problem with dist* * ributed container deployment in kubernetes is that the storage of container is ephemeral and will be destroyed once the container is killed.

* State management can be an issue when multiple replicas of a same application is running behind a load balancer.

### Possible solutions
* Create a persistence storage which can be attached to all the pods in the kubernetes deployment. Maintain consistency between pods by having a cron job which periodically synchronizes the state(uploaded files in this usecase) 
  * This cron job approach ensures eventual consistency depending on the time period on which we trigger the job

* Another approach is to maintain a block storage which can be mounted across across all the pods. One advantage with this mounting approach is that all the uploaded files in one of the pod will be instantly available to rest of all pods in the deployment. 
  * One potential drawback with this approach is that there the block storage will be a single point of failure.

### Proposed reference architecture

Following is the reference architecture which describes the state management in kubernetes using shared block storage approach
![Reference architecture](https://github.com/airavata-courses/autobots/blob/master/docs/Devops%20architecture_a4.png)

### Implementation

Based on the above mentioned trade offs between the approaches, we chose the second approach where we mount a device storage to all the containers so that the storage can be accessible by everyone.
We mapped the a folder `/data/` on the host machine to the folder `/usr/src/app/files/` on container. The files uploaded by the tus-client will be usually persisted in `/usr/src/app/files/` folder. Hence with this device storage mapping, all the uploaded files will be physically stored in `/data/` folder on the host machine.

With this approach, any number of pods can enter or exit the deployment and the previously uploaded files will always be saved on the host machine. Even if the pods are running behind a load balancer, the partially uploaded file hash will be stored on the host machine storage so that the same state can be accessible to all the pods irrespective of which ever pod serves the request.


#### Persistence storage state of the pods before any uploads

Following are the pods present under in a deployment
![Pods in deployment](https://github.com/airavata-courses/autobots/blob/master/docs/pods_list.png)

Persistence storage state of each of the pods before any uploads

![State of pods before file upload](https://github.com/airavata-courses/autobots/blob/master/docs/Initial_State_of_pods.png)



#### Persistence storage state of pods during file upload
Note that the same file hash is visible to all the pods in the deployment. We can also observe that the size of the folder is getting increased while the file is being uploaded and the changes are visible instantly to all the pods in the deployment.
![State during file upload](https://github.com/airavata-courses/autobots/blob/master/docs/Pod_State_During_Upload.png)