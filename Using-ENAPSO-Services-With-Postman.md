# Using ENAPSO Services with Postman

This document provides a guide on how to use ENAPSO services with Postman for knowledge graph operations. Before starting, make sure that your Postman collections and environments are set up. (Refer to [this link](https://github.com/innotrade/enapso-community/wiki/Importing-Postman-Collections-&-Environments))

## 1. Logging In
To use the APIs, first set up the environment, either local or custom. Then, send the login request to authenticate.
(Make sure you have selected the your desired environment from the top right end )

![Postman_hjstPyzomq](https://user-images.githubusercontent.com/36273585/220961514-6b92710a-ec9b-4d1f-a6b4-6e3fe4515c4c.png)


## 2. Reading Individuals
To read individuals from the environment, use the "Read Individuals" route in the Individual Management Service. In the request body, pass the IRI of the class. In response, all individuals of the class will be received.

![Postman_TFZgcD9qvT](https://user-images.githubusercontent.com/36273585/220963123-28e867ba-a865-4735-8549-9a28541ee82e.png)

## 3. Creating Individuals
To create individuals, use the "Create Individuals" route in the Individual Management Service. In the request body, pass the class for which individuals are to be created, along with the properties in records.

![Postman_4VYjYcAsbP](https://user-images.githubusercontent.com/36273585/220963194-3b977200-dd79-4bee-9a74-c069fc30d300.png)


## 4. Updating Individuals
To update an existing individual, use the "Update Individual" route in the Individual Management Service. Pass the updated values in the request body.

![Postman_qdFZaBQyLR](https://user-images.githubusercontent.com/36273585/220963270-e556b464-2920-4304-8c47-acb88a55be07.png)

## 5. Deleting Individuals
To delete individuals, use the "Delete Individuals" route in the Individual Management Service. Provide the class IRI and the IRI of the individual to be deleted in the request body.

![Postman_8pmVsqntYn](https://user-images.githubusercontent.com/36273585/220963423-539317d6-dc10-4268-a783-bcdb99b0f558.png)

## 6. Uploading Custom Ontology
To upload a custom ontology, use the GraphDB management service and the "Upload Ontology from a File" route. In this use case, the [DotNetPro](https://raw.githubusercontent.com/innotrade/enapso-community/main/dotnetpro_demo_ontology.owl) ( Right-click and save link as and download the file in your downloads directory on your computer) this file will be used To upload the ontology, select the ontology file in the request body, specify its format as "application/rdf+xml", and set its context and baseIRI.

![Postman_vyqrRsjOJe](https://user-images.githubusercontent.com/36273585/220962050-f1afed52-154f-4c69-9092-2f248f365ace.png)

Note: Other routes are available for uploading the ontology through data or replacement, and for uploading ontology in different formats. However, the "Upload Ontology from a File" route was used in this use case.

This guide provides a foundation for using ENAPSO services with Postman to perform knowledge graph operations.
