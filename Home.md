# Jenkins Docker Image runs Docker on host
The "[Official Jenkins Docker image](https://github.com/jenkinsci/docker#official-jenkins-docker-image)" works fine, but Jenkins can not start Docker in it without modifications:
* Docker must be installed in the image
* Jenkins user must be allowed to start Docker in the image
* Docker socket must be mapped to the image
* Flag --privileged must be set

This image contains the modifications for the first 2 issues, the others are solved by starting docker with:

    docker run -v /var/run/docker.sock:/var/run/docker.sock  --privileged
## How-To
This is on Fedora, commands may vary on other OS. Assume sudo.
### Install docker on host as service

    yum install docker
    systemctl start docker
    systemctl enable docker
### Test calling host docker from inside container
Save yourself some trouble and test this!

Start the docker image on docker and from inside that container start another docker container.

    docker run -v /var/run/docker.sock:/var/run/docker.sock --privileged -ti docker
This runs the docker image and opens a command line inside the image. Type:

    docker run hello-world; exit
To run the hello-world image and close the container.

You should not see any socket-permission-denied error!

