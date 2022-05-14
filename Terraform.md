# Terraform

Terraform allows for deployment of cloud resources to be done programmatically, ensuring a consistent infrastructure. There are a couple of use cases for this application:

1. Deploying to production
1. Deploying to developer environment, as some of the Cloud tools are not available for download on local
1. Deploying to test environment on PR created and on merge to main

We are currently working towards the first point.

## Prerequisites

### Understanding Service Principals
A service principal is a representation of an application object in the Azure AD tenant. It serves as an identity used by application, services and automation tools to access to the resources on Azure Cloud. It defines who can access the application and what resources the application can access. 

### Create a service principal
Steps to create a service principal can be found here: https://docs.microsoft.com/en-us/azure/developer/terraform/get-started-windows-powershell?tabs=bash#create-a-service-principal

- ~Make sure to copy the output from creating the credentials. These credentials are sensitive and should not be included into any source control. For this project, it is stored in Github Secrets~ Using OIDC, Client/Subscription/Tenant ID can be found on Azure Portal.

- In the case where the service principal credentials are lost. [reset the service principal credentials here](https://docs.microsoft.com/en-us/cli/azure/create-an-azure-service-principal-azure-cli#6-reset-credentials)

## Managing Terraform state file
<explain what the state file is and that it is stored in Azure Storage>

The state file is used by Terraform to keep track of the cloud resources deployed by our Terraform configuration files. A Terraform backend will determine where the state file is stored. 

By default, Terraform uses a local backend which stores the state file on the local disk where Terraform CLI is performed. This is fine if one developer is working on the project, however, there will be issues if multiple people are working on the project.

Terraform's support for remote backend will allow us to store the state file remotely on a shared storage such as a Azure Storage Account. 
- This allows the state file to be accessed between multiple developers to update the infrastructure if necessary. 
- Terraform remote backend supports state locking, preventing race conditions, data loss from happening during the shared usage of the state file

## How Terraform Works

## FAQ

> What happens when Creating, Updating & Deleting resources both outside & inside of existing Resource Groups managed by Terraform, are made through the UI?

> Is multiple state files required for multiple deployments e.g. developer environment deployment

> Will race conditions occur if a GitHub Action is running, and new commits are pushed to master thus triggering a new GitHub Action?

## To Do

1. How can we create a dependency chart such that the resources are being deployed in the correct order? Also, code has to be pushed in the correct order too.
1. Is it possible to detect infrastructure drift?
1. Should rollback be supported? Or are partial deployments safe, given that they are deployed in the correct order?
1. How should we manage the terraform and providers version