# Environment naming

## Definitions

- An **environment** is an Azure subscription that has been provisioned for a particular use.
- A **deployment** is a particular instance of a service and includes all its infrastructure components (DNS, Containers, Pods, Databases, Blob Storage, everything). In infrastructure terms this is often known as a *workload*.

## Terminology

The environments are __Development__ (DEV), __Test__ (TEST) and __Production__ (PROD).

These names come from Enterprise Infrastructure when they provision Azure subscriptions and so there isn't a lot of flexibility in these conventions so we should use them consistently ourselves.

Generally when Enterprise Infrastructure refer to _Pre-Prod_ they mean the __Development__ and __Test__ environments and to minimise confusion this terminology should be used rather than using Pre-Prod to refer to "staging" deployments for example.

__Development__ environments are not commonly used.

Predominately service teams use the term "Dev" to refer to local or virtualised development. These kinds of environments should be referred to as _Local_.

If the deployment uses a mix of locally run systems and ones hosted on a _DEV_ environment then it should be referred to as a __Development__ environment as the Local elements are dependent on the access to the DEV cloud subscription.

### Deployment naming

In the __Test__ environment it is possible to have the ephemeral _Review_ deployments and terminology is consistent here across the portfolio but the way that Review deployments are used varies.

Across the portfolio we use the term _Sandbox_ for deployments in __Production__ that are used to do integration testing with external third-parties. This is consistently used and should be maintained.

There are a number of terms used for the deployment that precedes the final user-facing deployment; we should consistently use the term _Staging_ for this kind of deployment.

The user-facing deployment has historically been called "Production" but this has caused a lot of confusion with the __Production__ environment. This deployment should be referred to as _Live_.

Both _Staging_ and _Live_ deployments should always be in the __Production__ environment.
