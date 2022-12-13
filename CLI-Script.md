
Our CLI script guides you in running the chaos engineering tool including the basic setup of the cert-manager in your system

Allowed Commands:

## Setup ##

```sh
chaos setup
```
This command installs the basic setup in your local system to support running our project. It sets up a kind cluster, installs cert-manager, pulls and loads antrea docker image, sets up an ingress, runs the deployment.yaml, service.yaml, and ingress.yaml files, to get the pods running for the application. It also sets up the custom issuer, that runs our scenarios.
To set up the custom chaos issuer, it runs the following commands internally, deploying all the required dependencies
make generate manifests
go mod tidy
make install
make deploy
make run &> output.log &
Finally, the namespace is created and the whole environment setup is complete in your local system

## Install the custom issuer ##
```sh
chaos deploy issuer -sleep <sleep_amount>
```
This command helps in installing the custom issuer in the user's local system. It first provides the user with namespaces available to choose from, to decide where to install the issuer. Once the namespace is chosen, the issuer is deployed and it shows the issuers running in the user's system

## Deploy the certificate ##
```sh
chaos deploy cert <name> <duration> <renewbefore>
```
This command helps in deploying a certificate in the user's local system. It first provides the user with namespaces available to choose from, to decide where to deploy the certificate. Once the namespace is chosen, the certificate is created using the name, duration, and renew before values given in the command

## Show the issued certificates ##
```sh
chaos show cert
```
This command shows all the certificates deployed in the chosen namespace. It first asks the user to choose from the existing namespaces.

## Deploy app ##
```sh
chaos deploy app
```
This command can be used to deploy an application. It asks for the deployment, service, and ingress file the user wants to use and sets up the application from the given YAML files

## Initiate network chaos ##
```sh
chaos create network-chaos
```
This command is to initiate the network chaos in the namespace. It first asks the user to choose from the available namespaces to create the block condition. When the user chooses the namespace, it deploys the deny.YAML to deploy the network chaos

## Remove network chaos ##
```sh
chaos remove network-chaos
```
This command is to remove the network chaos in the namespace. It first asks the user to choose from the available namespaces to remove the block condition created previously. When the user chooses the namespace, it removes the  network chaos by deleting the network policy chaos-rule

## Apply a file ##
```sh
chaos apply file
```
This command guides the user to deploy a file. The user can choose a file to deploy from the available files 

## Report ##
```sh
chaos get report
```
This command stores the report (logs while running the end-to-end script) in the output.log file. 

## Terminate ##
```sh
chaos terminate
```
This command terminates all the processes running for this project and frees up the IP ports used during this deployment. It shows all the available clusters for the user to choose from. Once the cluster is chosen, it is deleted and the other processes are terminated permanently
