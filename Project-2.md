### Introduction

Transferring large files over network can be tedious due to lost connection or network issues. This will be often observed when large files are transferred over the network. To alleviate the problem,we investigate a resumable file upload mechanism to support partial upload of the files and in case of network failure, when attempted to upload again, the file upload starts from when it left off.

For this we explored `tus` file upload protocol which supports resumable file upload.

### Architecture

Tus protocol computes a hash for the partial file it has uploaded at particular point in time. when a connection is lost, it resumes the upload using the already computed hash value

![Tus architecture](https://github.com/airavata-courses/autobots/blob/master/docs/tus.png)

### Goals
For the assignment 2 milestone, we planned to complete the partial upload functionality. For next milestones, we plan to build on top it by adding security and partial download support

### Implementation 
We used the open source implementation of the tus protocol
* Tus client - javascript
* Tus server - nodejs
* CI/CD - Jenkins