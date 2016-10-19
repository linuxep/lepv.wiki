1. Run "git pull" to get the latest changes

2. From the root of the project directory, run the docker command:
   docker build -f DockerBasic/Dockerfile -t mxu/lepv0.1 .

3. run "docker ps" to see if there is any running Docker container with image as "mxu/lepv0.1", if yes, stop and remove the container.

2. run this Docker command:

    `docker run -t -p 8889:8889 mxu/lepv0.1`

it will launch the website at http://localhost:8889