## Prerequisites

To use HyScale to deploy your services to K8s, you must have the following configurations and installations in place on your machine from which you wish to deploy your application:

1. Docker 18.09.x or above. Your Linux user should be part of the docker group and `docker.sock` should be present at /var/run/docker.sock (Default location) 
2. Kubernetes authentication credentials kubeconfig file having the cluster token placed at $HOME/.kube/config
3. Image registry credentials at $HOME/.docker/config.json . Make sure `config.json` has the latest auth creds by logging into the image registry using `docker login` prior to deployment.

If you do not have access to a kubernetes cluster and wish to deploy your application to a local cluster on your machine, you could try setting up [minikube](https://kubernetes.io/docs/tasks/tools/install-minikube/) or [kind](https://github.com/kubernetes-sigs/kind).


***

## Installation

### Linux

Open your terminal and enter the following:

```sh
curl -sSL https://get.hyscale.io | bash
```

### Mac 
Usage Pre-Requisites:

* JDK version 11 and above

1.Download the latest stable release:

    curl -L https://get.hyscale.io/mac -o hyscale

2.Make the hyscale binary executable.

    chmod +x ./hyscale

3.Move the binary in to your PATH.

    sudo mv ./hyscale /usr/local/bin/hyscale
4.Test to ensure hyscale is installed.
   
    hyscale --version


### Windows
Usage Pre-Requisites:

* JDK version 11 and above

1.Download the latest stable release from this [link](https://get.hyscale.io/win) Or run the below command in powershell.

     Invoke-WebRequest -Uri https://get.hyscale.io/win -OutFile hyscale.ps1               

2.Add the downloaded hyscale.ps1 to your PATH

3.Verify the installation by running the below command in the powershell window.

    hyscale.ps1 --version

*Note: The first time run would take time as the script downloads the required binary file. If you get an execution error, please set execution policy for current user, for more info refer [here](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/about/about_execution_policies?view=powershell-7) *


***


Note: Verified on CentOS, Ubuntu, Debian Linux, Mac and Windows.