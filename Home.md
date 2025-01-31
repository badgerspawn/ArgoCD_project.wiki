# What is ArgoCD?

## **Introduction**

Argo CD is a declarative, continuous delivery tool for Kubernetes applications. It follows the GitOps paradigm, which emphasizes the use of Git as a single source of truth for infrastructure and application configuration. In this page, we'll explore what GitOps is, how Argo CD works, and how it compares to other tools like [Flux](https://github.com/fluxcd/flux) .

## **What is GitOps?**
![GitOps-in-a-nutshell-768x307](https://github.com/user-attachments/assets/3b2205bb-6da4-48a8-bcfd-aa409f270c74)

GitOps is a set of practices that uses Git as the single source of truth for infrastructure and application configuration. It emphasizes the use of version control, automated testing, and continuous delivery to manage and deploy applications. The core principles of GitOps are:

- **Declarative configuration**: Configuration is stored in a Git repository and is declarative, meaning it describes what the desired state of the system should be.
- **Automated testing and validation**: Changes to configuration are automatically tested and validated before being applied to the system.
- **Continuous delivery**: Changes are automatically deployed to the system once they have been validated.

GitOps provides a number of benefits, including:

- **Version control**: All changes to configuration are tracked and versioned, making it easy to roll back to a previous version if something goes wrong.
- **Auditing and compliance**: All changes are recorded and can be audited, making it easier to demonstrate compliance with regulatory requirements.
- **Collaboration**: Multiple teams can collaborate on configuration changes using standard Git workflows.

[https://www.youtube.com/watch?v=f5EpcWp0THw](https://www.youtube.com/watch?v=f5EpcWp0THw)

## **What is Argo CD?**

> [!INFO]
> ![argologo](https://github.com/user-attachments/assets/f24039ca-fed3-4d59-840d-7515a4fecded)

> Argo CD is a continuous delivery tool that follows the GitOps paradigm. It uses a Git repository as the single source of truth for application configuration and automates the deployment of applications to Kubernetes clusters.

Here's how Argo CD works:

1. **Git repository**: Application configuration is stored in a Git repository.
2. **Argo CD**: Argo CD watches the Git repository for changes and automatically applies those changes to the Kubernetes cluster.
3. **Kubernetes cluster**: The Kubernetes cluster is updated to match the desired state described in the Git repository.

Argo CD provides a number of features, including:

- **Declarative configuration**: Argo CD uses a declarative configuration model, which means that you describe what you want to deploy, rather than how to deploy it.
- **Automated deployment**: Argo CD automates the deployment of applications to Kubernetes clusters.
- **Rollbacks**: Argo CD provides automated rollbacks, making it easy to revert to a previous version of an application if something goes wrong.

> [!INFO]
> In configuration management, "declarative" means defining the desired state of a system, specifying "what" you want to achieve, while "imperative" means explicitly instructing the system on how to reach that state

## **Comparison to** [Flux](https://github.com/fluxcd/flux)

[Flux](https://github.com/fluxcd/flux) is another popular continuous delivery tool that follows the GitOps paradigm. While both Argo CD and Flux provide similar functionality, there are some key differences:

- **Configuration model**: Argo CD uses a declarative configuration model, while Flux uses a imperative configuration model.
- **Deployment model**: Argo CD uses a push-based deployment model, while Flux uses a pull-based deployment model.
- **Scalability**: Argo CD is designed to scale to large, complex environments, while Flux is better suited to smaller environments.

## **System Architecture**

Here is a high-level overview of the Argo CD system architecture:

![0_WIw4EzeaPs_dHkjY](https://github.com/user-attachments/assets/5837d46c-6ea3-4717-b8b8-f71b3bd1d499)


## **Typical Setup**

Here is a typical setup for Argo CD:

- **Git repository**: Create a Git repository to store application configuration.
- **Argo CD**: Install Argo CD on a Kubernetes cluster.
- **Kubernetes cluster**: Create a Kubernetes cluster to deploy applications to.
- **Application configuration**: Store application configuration in the Git repository.
- **Argo CD configuration**: Configure Argo CD to watch the Git repository and deploy applications to the Kubernetes cluster.

[https://www.youtube.com/watch?v=MeU5\_k9ssrs](https://www.youtube.com/watch?v=MeU5_k9ssrs)[https://youtu.be/aWDIQMbp1cc?t=1m4s](https://youtu.be/aWDIQMbp1cc?t=1m4s)

## Installation Options

### Manual Install

[https://argo-cd.readthedocs.io/en/stable/getting\_started/](https://argo-cd.readthedocs.io/en/stable/getting_started/)

### Helm Install

[https://github.com/argoproj/argocd-example-apps.git](https://github.com/argoproj/argocd-example-apps.git)