App development involves some repeatable tasks like taking  backups, scaling up and down for dev-test environments & many other ad-hoc operations like exec-ing to a service container, debugging services, etc. These operations are necessary but may or may not be part of our deployment process always. 

To require developers/devops to prepare YAML files for all such one-off operations and do a full-cycle deployment process can be wasteful and time-consuming. To avoid this and simplify operations, there is a need to deal with application models directly rather than in terms of Kubernetes objects. 

#### Example

A developer is trying to test a DB schema migration, so before deployment, she may want to take a backup of their DB service+data. Typically, to do this she has to resolve the podname, PVC name, etc and then prepare relevant YAMLs to operate on the Kubernetes resources like VolumeSnapshot, PersistentVolumes, etc. HyScale wraps all these things in the form of **“App-centric Ops”**.

#### App-Centric Abstraction for Ops

While [hspec](https://github.com/hyscale/hyscale/wiki/Tutorial) is an abstraction at a declarative level for app deployment purposes, app-centric commands provide  an abstraction in an imperative style for performing operations. The commands that hyscale provides abstracts the underlying complexities involved to the end-user with minimal inputs, and with such inputs being in terminologies/concepts intuitively understood by most software professionals. 

Example of ops commands may include  :
1. Scaling a service dynamically up/down for load testing
2. Fetching out some service logs while debugging an issue.
3. Taking an on-demand service backup or an application backup while doing migrations etc.
4. Restoring a backup of a service or an application in a cluster.
5. Stop / Start / Restart your service.
6. Enabling/disabling auto-scaling on a specific service
7. Resizing your service volume data on overflow 
8. Enabling/disabling monitoring, tracing on a particular service

Currently, Hyscale provides a few abstraction ops with the following commands and more will be implemented as part of the RoadMap.

1.**Imperative Scaling**: Users can scale dynamically on-demand without having to undergo the entire deployment process to scale service replicas. 

  `hyscale scale service -s <servicename> -a <app> -n <namespace> [--up/--down/--to]=<number>`

2.**Service Logs**: Users can fetch the service logs using this command while debugging issues. Users will be able to deal with the replicas directly when there are multiple replicas of any service.

  `hyscale get service logs -s <servicename> -a <app> -n <namespace>`

3.**App & Service Status**: Users can get the status of the app or service. The Status abstracts the kubernetes error messages and deals with a limited set of status fields like RUNNING, NOT_RUNNING, NOT_DEPLOYED. 

 `hyscale get app status -a <app> -n <namespace>`

 `hyscale get service status -s <servicename> -a <app> -n <namespace>`

For other command implementations, please refer to our [Roadmap](https://github.com/hyscale/hyscale/wiki/Roadmap).


