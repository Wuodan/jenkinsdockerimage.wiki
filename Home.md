# Jenkins Docker Image runs Docker on host

The "[Official Jenkins Docker image](https://github.com/jenkinsci/docker#official-jenkins-docker-image)" works fine, but Jenkins can not start Docker in it without modifications:
* Docker must be installed in the image
* Jenkins user must be allowed to start Docker in the image
* Docker socket must be mapped to the image
* Flag --privileged must be set

This image contains the modifications for the first 2 issues, the others are solved by starting docker with:

    docker run -v /var/run/docker.sock:/var/run/docker.sock  --privileged
