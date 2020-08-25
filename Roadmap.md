## 0.9.X Roadmap ##

### New Features:

#### 1. Hyscale Ops ####
Repeatable tasks like taking a backup, restoring an app from backup, exec to a service container, debugging, stop/start of services, scaling a service manually on-demand, etc. These operations are necessary but may or may not be always part of the deployment process. They need to be abstracted and operated on top of Kubernetes. Hence, we called them as Ops in terms of application-centric deployments.
* [Backup and restore](https://github.com/hyscale/hyscale/issues/229)
 
#### 2. OTS (Off-the-Shelf) Services support ####
OTS applications are those which are readily available. One just need to pick them by specific version and use it in an overall application.
Some examples of OTS applications are mysql, redis, kafka, rabbitmq etc. In kubernetes, you can find helm charts for majority of OTS applications. This feature is to Support Helm workload support in HyScale Hence providing an Unified approach to deal with both bespoke and OTS applications.

#### 3. Ingress Support ####
Ingress support for application. Take abstracted ingress settings through hspec and then automatically generate Ingress Rules and provision ingress controller for the application in a namespace.
Support for multiple ingress controller providers like nginx, traefik, kong etc and an ability to select any ingress controller and generate Ingress Rules according to the selection.

#### 4. Hspec generator ####
This feature is to automatically generate a base hspec for your service when pointed your service's source code. It just finds out the stack your service is of and picks up the appropriate template specific to the stack. The generated hspec serves as a base hspec for your service and helps you to get started quickly and relieves the burden of writing hspec from scratch. You can then update hspec according to your service requirements like adding your own service related props and volumes etc.
  


