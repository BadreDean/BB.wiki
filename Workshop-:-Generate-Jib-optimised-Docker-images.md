
Jib builds optimized Docker images for Java applications, without the need to install Docker locally. Whereas traditionally a Java application is built as a single image layer with the application JAR, Jib’s build strategy separates the Java application into multiple layers for more granular incremental builds. When you change your code, only your changes are rebuilt, not the entire application.

The service-sdk-starter-core parent preconfigures the Jib plugin to work with Service SDK projects, to support the generation of Jib optimized Docker images. These images provide your application with the following tools:

Database drivers:

* mssql-jdbc

* oracle.ojdbc

* mysql-connector

Message broker binders:

* RabbitMQ

* ActiveMQ

* Kafka

The images are generated with the following defaults:

* Location is set to the Backbase Docker images repository. You can override this location with the docker.repo.url property.

* User is set to non-root.

Tags are set to latest and {version}.

The following sections show you how to generate these images as part of your service’s build:

* Generate a Jib Docker image in your Docker repo

* Generate a Jib Docker image in your local Docker daemon

To work with your generated image in your local environment, see Use a generated image locally.

For more information on Jib, see the Google Cloud Platform Blog post.

## Prerequisites
In order to build with Backbase Platform you need:

Access to a Backbase Platform developer environment.

A service with a parent of service-sdk-starter-core

## Generate a Jib Docker image in your Docker repo
To generate an image for your service into a Docker repo, follow these steps:

1. ### Optionally override properties in your POM file.


If the same property override applies for every build, define the override at the project level in your POM file. For example, to expose different ports and supply JVM parameters, add the following properties to your POM file:

`<properties>`
  `...`
  `<jib.container.ports>8081</jib.container.ports>`
  `<jib.container.environment>JAVA_TOOL_OPTIONS=-Xmx..,APPLICATION_NAME=app1</jib.container.environment>`
`</properties>`

            
          
2. ### Run the Maven command to build your image.

To generate the image for a single-module project, run the following Maven command:

`mvn package -Pdocker-image`

            
          
To generate the image for multi-module projects, add the relevant modules to the Maven command. For example:

`mvn -pl ..-my-banking-service,..-my-other-service package -Pdocker-image -am`

            
          
3. ### Optionally append additional Maven profiles to the main profile.

To customise the contents of your image, or modify the default plugin execution, append one or more of the following profiles to the main docker-image profile:

no-latest-tag: Disables pushing the :latest tag. Use this to prevent overriding the tag every time the same image name is built with different parameters.

trim-snapshot: Removes the -SNAPSHOT suffix from the default image tag derived from the project version.

no-jdbc: Excludes the database drivers JAR files.

no-scs: Excludes the cloud stream binders JAR files.

no-runtime: Excludes the embedded tomcat JAR files.

distroless-skip: Skips the plugin execution.

local-client: Builds the image to a local Docker daemon without pushing to the repository.

For example, to create an image without MQ binders and without overriding the latest tag, combine multiple profiles as follows:

`mvn package -Pdocker-image,no-scs,no-latest-tag`

            
          
4. ###  Optionally override properties at build time.

To override values for a particular build instance, use the command line. For example:

To override authentication details for the repo, use the following command line parameters:

-Djib.to.auth.username={user} -Djib.to.auth.password={pw}

            
          
To override the default project of experimental in your image’s name, use the following command line parameter:

-Ddocker.repo.project=staging

            
          
To override the default {version} tag, use the following command line parameter:

-Ddocker.default.tag=custom-tag-name

            
          
Tags specified in this -⁠Ddocker.default.tag don’t override any tags specified in the plugin’s own -⁠Djib.to.tags parameter.

To define multiple tags for the same generated image, use both -⁠Ddocker.default.tag and -⁠Djib.to.tags. For example, to define three different custom tags, use the following command line parameters:

-Ddocker.default.tag=custom1 -Djib.to.tags=custom2,custom3

            
          
A full example build command is as follows:

`mvn package -Pdocker-image -Ddocker.repo.project=staging -Djib.to.auth.username={user} -Djib.to.auth.password={pw}`

            
          
5. ### Check your image is generated.

Generated images follow the naming convention: {repo}/{project}/{artifactId}:{tag}. If your POM file has an <artifactId> of my-banking-service and a <version> of 1.0.0, and the docker.repo.url property is overridden to my.docker.repo, the example build command above generates the image my.docker.repo/staging/my-banking-service:1.0.0.

## Generate a Jib Docker image in your local Docker daemon
To generate a local Jib Docker image that is stored directly in your local Docker daemon, run the following Maven command:

`mvn package -Pdocker-image,local-client`

            
          
## Use a generated image locally
To save a repository image to your local environment, run the following Maven command:

`docker pull my.docker.repo/staging/my-banking-service:1.0.0`

            
          
To run the image in your local environment, run the following Maven command:

`docker run --rm -it -p 8080:8080/tcp my.docker.repo/staging/my-banking-service:1.0.0`

            
          
Ensure the Maven profile for building docker images isn’t active when building and publishing your application release artifacts.
