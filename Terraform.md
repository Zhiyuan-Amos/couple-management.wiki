# Terraform

Terraform allows for deployment of cloud resources to be done programmatically, ensuring a consistent infrastructure. There are a couple of use cases for this application:

1. Deploying to production
1. Deploying to developer environment, as some of the Cloud tools are not available for download on local
1. Deploying to test environment on PR created and on merge to main

We are currently working towards the first point.

## Pre-Terraform Work

Terraform requires a storage to store the state file. <explain what the state file is and that it is stored in Azure Storage>

## How Terraform Works

## FAQ

> What happens when Creating, Updating & Deleting resources both outside & inside of existing Resource Groups managed by Terraform, are made through the UI?

> Is multiple state files required for multiple deployments e.g. developer environment deployment

> Will race conditions occur if a GitHub Action is running, and new commits are pushed to master thus triggering a new GitHub Action?

## To Do

1. How can we create a dependency chart such that the resources are being deployed in the correct order? Also, code has to be pushed in the correct order too.
1. Is it possible to detect infrastructure drift?
1. Should rollback be supported? Or are partial deployments safe, given that they are deployed in the correct order?