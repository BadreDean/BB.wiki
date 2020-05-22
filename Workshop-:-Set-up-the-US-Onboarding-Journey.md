The Flow Platform provides an Onboarding and Origination Journey catalog that contains the US Onboarding Journey as one of the Flow Reference Journeys.

## Prerequisites
Before you can set up the US Onboarding Journey, you need to:

* Create a local developer environment

* Set up a widget development environment

* Set up Onboarding and Origination Journey catalog

Ensure that the following services are up and running:

* The docker image containing the database is up and running.

* The Infrastructure and Platform Services is up and running.

* The Onboarding and Origination Journey catalog is downloaded and set up.

## Set up the US Onboarding Journey
Complete the prerequisite steps before trying to set up US Onboarding Journey.

To set up the US Onboarding Journey, perform the following steps:

1. Start the US Onboarding Journey backend service

 a. In a new terminal, navigate to the us-onboarding-be-reference directory:

`cd <backbase_dir>/ono-journeys/onboarding-us-journey/us-onboarding-be-reference`

            
          
 b. Run the following command:

`mvn clean install`

            
          
 c. Navigate to the us-onboarding-service-reference directory:

`cd <backbase_dir>/ono-journeys/onboarding-us-journey/us-onboarding-be-reference/us-onboarding-service-reference`

            
          
 d. Run the following command:

`mvn spring-boot:run -Dspring-boot.run.profiles=ips`

            
          
2. Set up the US Onboarding Journey frontend applications.

The widget development environment must be correctly set up before starting the frontend application.

 a. In a new terminal, navigate to the us-onboarding-ang-reference directory:

`cd <backbase_dir>/ono-journeys/onboarding-us-journey/us-onboarding-ang-reference`

            
          
 b. Run the following command:

`npm i`

            
          
This will install all the required node modules in the us-onboarding-ang-reference directory.

3. Run US Onboarding Journey application.

In the same terminal, ensure you are in the correct directory us-onboarding-ang-reference.

 a. Run the following command:

`npm run start:onboarding`
         
 b. Access the US Onboarding Journey application in your browser using: http://localhost:4201/

4. Run US Onboarding Journey Case Manager.

This project also provides the Case Manager for the US Onboarding Journey. The Case Manager can be started next to the US Onboarding Journey application.

 a. In a new terminal, navigate to the us-onboarding-ang-reference directory:

`cd <backbase_dir>/ono-journeys/onboarding-us-journey/us-onboarding-ang-reference`

            
          
 b. Run the following command:

`npm run start:case-manager`

            
          
 c. Access the Case Manager in your browser using http://localhost:4202/

Note: You have to log in as a user persona in a separate browser tab before you can view the Case Manager.

5. Log in to the US Onboarding Journey Case Manager.

The Case Manager of the US Onboarding Journey uses personas with different permissions. For example, the Manager persona can view cases, and statistics, but cannot complete tasks. The User persona can view cases, and close tasks, but cannot view statistics, process or dmn definitions. To have access to all features you need to log in as a User persona.

 a. In your browser, navigate to http://localhost:8080/gateway/api/auth/login

 b. Log in using the User persona credentials:

Username: user

Password: user

c. Open the US Onboarding Journey Case Manager in a different browser tab, navigate to http://localhost:4202/

The table below contains a set of user personas, their credentials and a description about their permissions.

Personas	Description	Credentials
Manager

The manager views cases, and statistics, but cannot complete tasks.

Username: manager

Password: manager

User

The user views cases, and closes tasks, but cannot view statistics, process or dmn definitions.

Username: user

Password: user

## Alternative settings for the US Onboarding Journey
Enable 3rd party integrations (Twilio & Socure)

The 3rd party integrations are by default disabled and makes use of mock services. To activate the active real integrations, perform the following actions:

Activate real integrations with Twilio

Register with Twilio (link: https://www.twilio.com/)

Add the account-sid, auth-token & service-id to the application.yaml file.

Add "twilio" to the profiles command.

Activate real integrations with Socure

Register with Socure (link: https://www.socure.com/)

Add the api-key to the application.yml file.

Add "socure" to the profiles command.

Run the following command to include Socure and Twilio integrations:

`mvn spring-boot:run -Dspring-boot.run.profiles=ips,twilio,socure`

            
          
Using the MySQL database

The US Onboarding Journey backend service makes use of an in-memory database by default called H2. If you wish to use MySql, use the docker images provided by IPS.

In a new terminal, navigate to the platform directory:

`cd <backbase_dir>/platform/`

            
          
Run the following command:

`docker-compose up`

            
          
In a new terminal, navigate to the us-onboarding-service-reference directory:

`cd <backbase_dir>/ono-journeys/onboarding-us-journey/us-onboarding-be-reference/us-onboarding-service-reference`

            
          
Run the following command:

`mvn clean -Pclean-database`

            
          
If mysql schema is already present it will be replace with a new empty one.
Start up the application by running the following command:

`mvn spring-boot:run -Dspring-boot.run.profiles=ips,mysql`

            
          
Note: It is important to add the mysql profile to the command.

Create a Docker Image of US Onboarding Journey backend service.

Complete the following steps to generate a docker image.

In a new terminal, navigate to the us-onboarding-be-reference directory:

`cd <backbase_dir>/ono-journeys/onboarding-us-journey/us-onboarding-be-reference`

            
          
Run the following command:

`mvn clean install -Pdocker`

            
          
If you have the IPS and MySQL running locally, perform the following step.

Run the following command:

`docker run -e "SIG_SECRET_KEY=JWTSecretKeyDontUseInProduction!" \`
  `e "REGISTRY_HOST=host.docker.internal" \`
  `e "CAMUNDA_MYSQL_HOST=host.docker.internal" \`
  `e "SPRING_PROFILES_ACTIVE=ips,mysql" \`
  `p 4600:4600 -it harbor.backbase.eu/experimental/onboarding-service-us:latest`

            
          
Troubleshooting the US Onboarding Journey
IPS profile not running

The US Onboarding Journey uses IPS Edge Service and Registry Service. Ensure that these are started.

In a new terminal, navigate to the platform directory:

`cd <backbase_dir>/platform/`

            
          
Run the following command:

`mvn blade:run`

            
          
3rd Party Providers not setup

The keys for Socure and Twilio need to be provided if you want to use these services. The configuration for these services, should be set in the application.yml.

File: application.yaml

> integrations:
>     twilio:
>       account-sid:{{changeToProvidedAccountSid!}}
>       auth-token: {{changeToProvidedToken!}}
>       service-id: {{changeToProvidedServiceId!}}
>     socure:
>       api-key: {{changeToProvidedApiKey!}}
>       api-endpoint: https://sandbox.socure.com/api/3.0/EmailAuthScore
            
          
MySQL Database not working

Please make use of the MySQL database provided as docker images within the platform directory.

In a new terminal, navigate to the platform directory:

`cd <backbase_dir>/platform/`

            
          
Run the following command:

`docker-compose up`

            
          
If this command fail, check if you have any Docker images running.

`docker ps -q`

            
          
If there are older versions of the docker images running, you can clean them up running the following commands:

`docker stop $(docker ps -q)`
`docker rm -f $(docker ps -a -q)`
`docker rmi -f $(docker images -q)`

            
          
Check to see if there are any docker images still running.

`docker ps -q`

            
          
Start the docker images.

`docker-compose up`

            
          

***

***
