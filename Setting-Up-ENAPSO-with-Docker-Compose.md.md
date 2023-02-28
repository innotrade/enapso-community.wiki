# ENAPSO Services On-Prem with Docker Compose

ENAPSO is a semantic middleware that provides various tools and services for implementing semantic technologies in your business operations. ENAPSO Services on Prem is an on-premise solution that enables you to deploy the ENAPSO services on your own infrastructure. 
This document explains how to run ENAPSO Services on Prem solution with Docker Compose.

## Prerequisites

Before you start the installation process, please make sure that you have Docker and Docker Compose installed on your machine.

## Installation Process

1. Clone the ENAPSO repository:

    ```
    git clone https://github.com/innotrade/enapso-community.git
    ```

2. Navigate to the onprem-resources/docker directory:

    ```
    cd enapso-community/onprem-resources/docker
    ```

3. Update the .env file:

The `.env` file contains the default credentials that can be used for GraphDB, Keycloak, Redis, and Nginx. Update the file as per your requirements.

- You can use any text editor to update the `.env` file.
- The following are the environmental variables passed:
  - `host`: This is the host from which the APIs would be available.
  - `schemes`: This could be either http or https.
  - `security_authentication`: The security is currently setup with Keycloak, this could later be changed to some other IAM after setting it up.
  - `security_authorization`: The security is currently setup with Keycloak, this could later be changed to some other IAM after setting it up.
  - `graphdb_cache`: The graphdb cache is setup as local as it uses redis to maintain the same cache in all the services.
  - `graphdb_dbUrl`: This is the GraphDB URL which would be setup as your container of the GraphDB such as `http://<servicename>:7200`. In this case, our container of GraphDB is called graphdb therefore it becomes `http://graphdb:7200`.
  - `graphdb_triplestore`: This is the kind of triple store that is being used.
  - `graphdb_schema`: This is the initial schema (GraphDB repository) that you would want to use in the initial mode.
  - `graphdb_user` and `graphdb_pass`: These are the credentials of GraphDB.
  - `postgres_db`: This is the name of the database that was set in the Postgres earlier.
  - `postgres_user` and `postgres_password`: These are the credentials of Postgres.
  - `keycloak_host`: This is the Keycloak host address according to its container name. In this case, the container name is “Keycloak”.
  - `keycloak_frontend_url`: This is the Keycloak frontend URL at which you would be able to see your Keycloak dashboard. The URL at which this is accessed would be provided here for Keycloak security reasons.
  - `redis_host`: This is the Redis host mainly the container name of the redis.
  - `redis_port`, and `redis_password`: These are the credentials of Redis.
  - `graphdb_namedGraph`: This is set for the default named graph set for the view management service.

4. Login to GitLab Container Registry:

To pull the images from the GitLab Container Registry, you need to log in using the following command:
```
docker login 19459-gitlab-85d53-registry.nws.netways.de -u <username> -p <token>
```

Replace <username> and <token> with your GitLab Container Registry credentials that would be provided to you.

5. Run the Docker Compose command:


To run the ENAPSO Services on Prem solution, Please ensure that Docker is running on your machine. If it's not already running, please start Docker and then proceed with the following command:

> **Note**
> For Mac, you need to configure shared paths (enapso-community/onprem-resources/docker) from Docker -> Preferences... -> Resources -> File Sharing. This is required before running the command.

```
docker-compose up -d
```

 This will start all the services, and the `-d` flag is used to run the services in the background.

## Conclusion

In this conclusion, we want to update that after running the solution, users can download the local postman environment from [this link](https://raw.githubusercontent.com/innotrade/enapso-community/main/onprem-resources/Local.postman_environment.json) (To download, open the link and select "Save As" to save the file postman environment and import it.
)


Also, users can follow [this link](https://github.com/innotrade/enapso-community/wiki/Importing-Postman-Collections-&-Environments) for further information on how to import the collections and environments:


In summary, we have discussed the steps to run the ENAPSO Services on Prem solution with Docker Compose. Follow the steps carefully, and if you face any issues, please reach out to the ENAPSO support team for assistance.

