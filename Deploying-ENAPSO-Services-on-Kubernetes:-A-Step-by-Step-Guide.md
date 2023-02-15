# Introduction
This guide provides step-by-step instructions for deploying ENAPSO services on a Kubernetes platform. The process involves acquiring a secret access token from your team, setting up the required config map file, applying the YAML file for deployments and services, and setting up the ingress rules.

To follow this guide, you will need to have the following files in a separate "Onprem-resources" folder at the root of the repository:
* enapso-config.yaml
* enapso-deploy-svc.yaml
* enapso-ing.yaml (if using ingress)

Make sure to adjust the data in the enapso-config.yaml file according to your setup.



## Prerequisites
- Access to a Kubernetes platform
- Knowledge of kubectl command line tool
- Docker registry access token
- Config map file Onprem-resources/enapso-config.yaml
- YAML file for deployments and services Onprem-resources/enapso-deploy-svc.yaml
- Ingress rules file Onprem-resources/enapso-ing.yaml (if using ingress)
- GraphDB YAML file Onprem-resources/enapso-graphdb-deploy-svc-pvc.yaml


## Step-by-step Guide


Deploy GraphDB
Apply the GraphDB YAML file enapso-graphdb-deploy-svc-pvc.yaml using the following command:


```
kubectl apply -f enapso-graphdb-deploy-svc-pvc.yaml

```

This will deploy the GraphDB container, service, and storage claim.

######  Important
After deploying GraphDB, create an initial tenant with a name of your choice (for example, `enapso-system`), and set the credentials in the `enapso-config.yaml` file. **The repository name, username, and password should be passed in the `enapso-config.yaml` file for later use. This is important for connecting to the GraphDB.**



## Steps

1. Create Docker Registry Secret
To create the Docker registry secret, run the following kubectl command:

```
kubectl create secret docker-registry gitlab-registry-enapso-sdk  --namespace <NAMESPACE> --docker-server='19459-gitlab-85d53-registry.nws.netways.de' --docker-username=<DOCKER_USERNAME> --docker-password=<DOCKER_PASSWORD> -o yaml --dry-run=client | kubectl apply -f -
```

Here, replace the <SECRET_NAME> ( you could set it as gitlab-registry-enapso-sdk as it would be the same in the enapso-deploy-svc) and <NAMESPACE> placeholders with your desired values. <DOCKER_SERVER> is the registry server ('19459-gitlab-85d53-registry.nws.netways.de' ), and <DOCKER_USERNAME> and <DOCKER_PASSWORD> should be set to your access token credentials.

2. Set up Config Map File
Set up the enapso-config.yaml file with the necessary configurations for your setup. Here's an example configuration:

```
host: localhost/[yourhost]
schemes: http/https
security_authentication: keycloak
security_authorization: keycloak
graphdb_cache: local
graphdb_dbUrl: http://graphdb:7200/
graphdb_triplestore: graphdb
graphdb_schema: Test
graphdb_user: admin
graphdb_pass: root
keycloak_host: http://keycloak:8080/
redis_host: redis-master
redis_port: "6379"
redis_password: <your password>
graphdb_namedGraph: http://ont.enapso.com/enapso-sparql-templates
```

Adjust the data according to your setup.

3. Apply YAML File for Deployments and Services
Apply the YAML file enapso-deploy-svc.yaml for deployments and services. Run the following command:

```
kubectl apply -f enapso-deploy-svc.yaml
```

This will pull all the images from the registry with the secret you created and run them in your Kubernetes environment. The ports on which the services are running have already being set up here. You can modify the number of replicas as per your needs. You can also set the services to clusterIP type if you require that.

4. Verify that Services are Running
Verify that all the pods are running with the following command:

```
kubectl get pods

```


This should show all the pods are running. If there's any error, please contact your support team.

5. Set up Ingress Rules
Set up the ingress rules with the file enapso-ing.yaml. If you're using the AWS Application Load Balancer (ALB), the rules should be set up accordingly. If you're using ingress, you can take over the rules and specify your own basepath to reach the services. The ports are already configured in it.

## Conclusion
You have now successfully deployed SDK services on your Kubernetes platform! If you have any questions or concerns, please contact your support team.
