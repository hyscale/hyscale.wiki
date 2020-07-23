Deployment failures at Kubernetes are cryptic and not intuitive for debugging. Users need to identify the errors from pod logs, pod events (describe pod), pod status, resources associated to pods, etc. Users have to go back and forth querying multiple resources effectively executing a flowchart in their mind to troubleshoot the error which makes it very cumbersome, time-taking and repetitive. 

***

### Simplified Troubleshooting 

When an issue occurs during deployment, abstraction helps users rapidly troubleshoot. Such an abstraction would automatically run the necessary steps behind the scenes to determine the potential cause of the error in general developer terminology. HyScale provides an app-centric abstraction to solve these complexities involved. 

#### Example Scenario 1 -CrashLoopBackOff

For example, when a particular pod fails with a “CrashLoopBackOff”, the user does not get to know what went wrong exactly.For instance, the CrashLoopBackOff might be due to health check failure, start command failures or a missing entrypoint in the image , multiple restarts of the pod etc. 

#### Example Scenario 2 -Pending Pod

Another example could be a ‘Pending Pod’, what could be the problem ? In this case, HyScale will determine whether it is due to “Pending Volume that has not attached to the Pod” or “insufficient memory in the cluster” or some other reasons.

***

Below table shows several of complex error messages in Kubernetes and the possible causes as determined by HyScale,
 in a simple and understandable way.

<table class="tg">
<thead>
  <tr>
    <th class="tg-0pky">K8S Error message</th>
    <th class="tg-0pky">HyScale Error message</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky">CrashLoopBackOff</td>
    <td class="tg-0pky">Service observed to be crashing. Please verify the startCommands in hspec or CMD in Dockerfile</td>
  </tr>
  <tr>
    <td class="tg-0pky">CrashLoopBackOff</td>
    <td class="tg-0pky">Service container exited abruptly<br>Possible errors in ENTRYPOINT/ CMD in Dockerfile or missing ENTRYPOINT.</td>
  </tr>
  <tr>
    <td class="tg-0pky">CrashLoopBackOff ⇄ Running</td>
    <td class="tg-0pky">Health checks specified for service failed 3 times in succession.</td>
  </tr>
  <tr>
    <td class="tg-0pky">ImagePullBackOff</td>
    <td class="tg-0pky">Incorrect registry credentials</td>
  </tr>
  <tr>
    <td class="tg-0pky">ImagePullBackOff/ErrImagePull</td>
    <td class="tg-0pky">Invalid Image name or tag provided. Recheck the image name or tag in &lt;myimage&gt; service spec.</td>
  </tr>
  <tr>
    <td class="tg-0pky">ImagePullBackOff/ErrImagePull</td>
    <td class="tg-0pky">Missing target registry credentials for &lt;myregistry&gt;.</td>
  </tr>
  <tr>
    <td class="tg-0pky">Pending</td>
    <td class="tg-0pky">Cannot accommodate new services as the cluster is full. Please contact your cluster administrator to add cluster capacity or deploy to a different cluster.</td>
  </tr>
  <tr>
    <td class="tg-0pky">Pending</td>
    <td class="tg-0pky">Cannot provision new volumes, no storage class configured in your cluster. Please contact your cluster administrator.</td>
  </tr>
  <tr>
    <td class="tg-0pky">Pending</td>
    <td class="tg-0pky">Deployment is still in progress, service is not yet ready. Try querying after sometime.</td>
  </tr>
  <tr>
    <td class="tg-0pky">OOMKilled</td>
    <td class="tg-0pky">Out of memory errors. Not enough memory to run &lt;myservice&gt;. Increase the memory limits in service spec and try redeploying.</td>
  </tr>
  <tr>
    <td class="tg-0pky">Error</td>
    <td class="tg-0pky">Service startup commands failed with exitcode 1. Possible errors in startCommands in service spec or ENTRYPOINT/CMD in Dockerfile</td>
  </tr>
</tbody>
</table>

***

The following flow chart explains the troubleshooting flow for any deployments in Kubernetes.

<img src="https://github.com/hyscale/hyscale/blob/master/docs/images/troubleshooting.jpg"/>

Concept Image Credit: [learnk8s.io](https://learnk8s.io/troubleshooting-deployments)

The greyed out boxes indicate error conditions which occur in a plain kubernetes deployments but are prevented by deploying using HyScale because it automates the process of kubernetes yaml generation. 

The conditions in pink are automated by HyScale with the troubleshooting flow. 

The blue boxes are the actions that need to be performed by the user once the issue is identified.

The rest of the conditions are planned for future implementation.

