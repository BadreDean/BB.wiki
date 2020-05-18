# Use the containers
A well-organized guide to popular Docker commands can be found here 2. For convenience, below are some commands to get you started. The following examples use the repo.backbase.com/backbase-docker-releases/registry:IPS-1.11.8-latest 2 Backbase Docker image.

## Prerequisites: Docker
Docker for Linux or Docker Desktop for Mac or Docker Desktop for Windows .

## Run a Backbase Docker container
The above commands can be helpful but the real basics of running Backbase Docker container involves pulling the public image and running the container.

## Run a Docker image
The first time, you will need to log in with your credentials:

> docker login https://repo.backbase.com/backbase-docker-releases

            
          
Now you can try:

`docker run --name test --rm -p 8080:8080 repo.backbase.com/backbase-docker-releases/registry:IPS-1.11.8-latest`

            
          
Note: The docker run command is very powerful and versatile. For full documentation, type docker run --help or visit the help page 2.

You can now open a web browser http://localhost:8080/ 2. You should see the Eureka status page.

NOTE: If you forget to add the tag IPS-1.11.8-latest while using the repo.backbase.com/backbase-docker-releases/portal:IPS-1.11.8-latest image, it will automatically try to use the default tag, latest, and fail. Please always use the versions provided

`docker run repo.backbase.com/backbase-docker-releases/registry`
Using default tag: latest
Error response from daemon: manifest for repo.backbase.com/backbase-docker-releases/registry:latest not found: manifest unknown: The named manifest is not known to the registry.

            
          
## Quick demo
Backbase services normally need a database, a message broker and other services to work properly. Compose is a tool for defining and running multi-container Docker applications.
As a demo here you can find a small Docker Compose file with:

MySQL database
ActiveMQ message broker
IPS services: Edge, Registry, Token converter and a demo Auth Service
some CX6 services: Portal, Content Services and Provisioning

Download the file : 

# https://github.com/BadreDean/backbase/blob/master/docker-compose.yaml

services:

 
Login first if you didn’t do it earlier

`docker login https://repo.backbase.com/backbase-docker-releases`

            
          
And then just run:

`docker-compose up`

            
          
In http://localhost:8761 3 you can see the services in registering in Eureka one by one. When everything is up & running you can import 2 CX Manager:

`java -jar cx6-import-tool-cli.jar --import editorial-collection.zip --username admin --password admin --target-ctx http://localhost:8080/api/provisioning --auth-url=http://localhost:8080/api/auth/login`

`java -jar cx6-import-tool-cli.jar --import experience-manager.zip --username admin --password admin --target-ctx http://localhost:8080/api/provisioning --auth-url=http://localhost:8080/api/auth/login`

            
          
http://localhost:8080/api/cxp-manager 2 should be there afterwards.

Conclusion
I hope this small introduction helps you to understand Backbase Docker approach and how to access and use our Docker images for your own benefit.
