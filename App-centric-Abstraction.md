Kubernetes [defines](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.18/) hundreds of objects and attributes. Most of these terminologies and concepts are new and unfamiliar even to a seasoned developer or devops professional. And though not everything is needed for every app, even knowing what is needed and what the implications are can be hard. 

Despite all the well-known benefits of containers, this makes adoption, maintenance and troubleshooting quite difficult, tedious and error-prone. This is much the same as how dealing with the browser DOM was difficult in Javascript (but not impossible) and then later made much easier with jQuery. HyScale's goal is to bring such a layer on top of Kubernetes. For an abstraction to succeed, it must reduce the learning curve greatly, result in lesser code to write/maintain and also reduce the amount of [leakage](https://www.joelonsoftware.com/2002/11/11/the-law-of-leaky-abstractions/).


***


**Building an app-centric abstraction for Kubernetes**

<img alt="Building an app-centric abstraction for Kubernetes" src="https://github.com/hyscale/hyscale/blob/master/docs/images/hyscale-abstraction.png" width="750" />

For more on this subject, see:
https://www.cncf.io/webinars/simplifying-app-migration-k8s-with-app-centric-abstraction/
