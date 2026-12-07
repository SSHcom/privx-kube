# **Breaking Changes**

## HAProxy Ingress Controller Annotations

The HAProxy Ingress Controller 3.4 release removed configuration-snippet annotations. This release replaces these annotations with Global, Defaults and ValidationRules resources, following HAProxy’s recommendation to use custom resources and validated custom annotations. Existing deployments must update their controller configuration as described in the upgrade instructions.

## NGINX Port Behavior

The nginx port behavior has changed in PrivX 45 to fix client certificate authentication.
Because of this, rollback to PrivX 44 or older may fail if the old `nginx-config`
ConfigMap is not restored before `helm rollback`.

## **PrivX 46: logging defaults**

Starting with PrivX 46, the Helm chart’s default log level changes
from DEBUG to INFO, and the default trace level changes from 3 to 0.
This reduces logging verbosity by default.

No action is required if you already explicitly override these settings
through a custom values file or Helm parameters.

To retain the previous behavior, set `level.log: DEBUG` and
`level.trace: 3` for the affected services in your custom Helm values
file or deployment parameters. Keep these overrides separate from
the chart’s bundled `values.yaml` so they persist across upgrades.

# privx-kube

privx-kube is a means to deploy [PrivX](https://www.ssh.com/products/privx/) in
a kubernetes cluster.

## Introduction
This repo contains the PrivX helm chart that can be used to deploy the supported
versions of PrivX on Kubernetes.

For more information on PrivX, please find the documentation
[here](https://privx.docs.ssh.com/). An architecture diagram for PrivX on
Kubernetes can be found [here](https://privx.docs.ssh.com/docs/knowledge-base/privx-on-kubernetes#architecture-diagram-for-privx-on-kubernetes).

For a list of Kubernetes resources that are deployed, please check
[here](docs/resources.md).

## Prerequisites

- Kubernetes >= 1.23
- Kubectl >= 1.23
- Helm >= 3.6.X
- HAProxy Ingress Controller >= 3.2.0
- Volume/Storage requirements as described below

### Volume Requirements
PrivX depends on its different components to be able to share storage for it to work
correctly. For this reason, it is important that a choice for storage is made in
such a way so that the following requirement is fulfilled:

#### Support for ReadWriteMany AccessMode:
    This is required because it allows the PrivX pods to be able to share storage
    and at the same time, the pods can be on different nodes in the cluster, which
    allows for PrivX to be scalable in Highly Available (HA) fashion.

#### Support for ReadWriteOnce AccessMode:
    If for any reason, ReadWriteMany access mode is not available, the next best
    option is to have the ReadWriteOnce access mode for the storage. The only
    downside to this is that all the pods in a PrivX deployment would have to be
    co-located in a single node. This makes it prone to failure if the node goes
    down and manual intervention will be needed and possible loss of data.

## Pre-Install requirements

The helm chart for PrivX makes a few assumptions and those have to be in place
for PrivX to work.

### Ingress Controller

The provided Helm chart requires HAProxy Kubernetes Ingress Controller **3.2 or newer**, with the v3 Global, Defaults and ValidationRules CRDs installed. This refers to the controller version, not the Helm chart version.

Configure the controller using the settings provided in [values-overrides/ingress.yaml](values-overrides/ingress.yaml). The PrivX chart creates the resources but does not configure the controller to consume them.

As in any kubernetes cluster, a gateway or ingress is required to reach the
application. PrivX uses the HAProxy Ingress Controller as the ingress controller.

**NOTE: Please keep [this](docs/ingress.md) information in mind if an Ingress
Controller or a similar component other than the one mentioned above is used.**

The purpose of the ingress controller is to setup ingress to the PrivX
microservices in a dynamic way. _privx-kube_ provides an override file
[ingress.yaml](values-overrides/ingress.yaml) with the TCP port mappings and
headers PrivX requires.

Depending on the type of Kubernetes cluster, this file might require further
settings (for example, load balancer settings). But the main requirement after installing
the ingress controller is that it should be accessible for the clients that
would end up using PrivX.


### Working Postgres Database

PrivX uses Postgres database for relational transactions and internal
notifications. Therefore, it is important that a database is available either
internally in the cluster or outside of the cluster.

Once the database is present, the following values in the file
[privx.yaml](values-overrides/privx.yaml) should be changed for privx to be able
to reach and interact with the database.

    - db.address (database address) [mandatory]
    - db.port (database port) [mandatory]
    - db.name (database name) [mandatory]
    - db.sslmode (database sslmode) [optional: default value=`verify-full`]
    - db.sslDBcertificate (database string certificate) [mandatory if db.sslmode is `verify-full` or `verify-ca` and certificate file is not uploaded and the certificate is not inherently trusted]
    - db.admin.createDB (true: create db.name, false: skip) [optional: default value=`true`]
    - db.admin.createDBUser (true: create db.user, false: skip) [optional: default value=`true`]
    - db.admin.name (database admin username) [mandatory if either db.admin.createDB or db.admin.createDBUser is true]
    - db.admin.password (database admin password) [mandatory if either db.admin.createDB or db.admin.createDBUser is true]
    - db.user.name (database privx user) [mandatory]
    - db.user.password (database privx user password) [mandatory]

**NOTE: The values db.sslmode and db.sslDBcertificate are important to setup**
**correctly. More details on how to use these can be found [here](db-certificate.md).**

### Namespace

PrivX should be deployed in the `privx` namespace. To create the namespace, do
the following:

```
kubectl create namespace privx
```

### Certificates

PrivX assumes that at least two kubernetes secrets with specific certificates
are present in the `privx` namespace.

1. `privx-tls` (Used for storing server certificate for HTTPS Ingress)
2. `privx-ca-secret` (Used for storing CA certificate that issued the server
   certificate)

The first certificate can be valid for a short duration and is used for securing
the ingress endpoints. The purpose of the second certificate is to be valid for
a longer duration so that any clients that rely on proxies and extenders can
utilize it for a long-living configuration. The value `ingress.common.hosts[*].host` in
the file [privx.yaml](values-overrides/privx.yaml) must be changed to the
domain(s) that these certificates are issued for.

To create `privx-tls` use the following command:

```
kubectl create secret tls privx-tls \
    --cert=<Path to cert file> \
    --key=<Path to key file> \
    --namespace privx
```

To create `privx-ca-secret` use the following command:

```
kubectl create secret generic privx-ca-secret \
    --from-file=ca.crt=<Path to ca cert file> \
    --namespace privx
```

**NOTE: The names of the secrets should match exactly**

### Volume Claims

PrivX assumes that a volume claim named `privx-claim` be present with
`ReadWrite(Once/Many)` access.

**NOTE: The names of the volume claim should match exactly**

### PrivX license

The value for `ms.licensemanager.licenseCode.prod.value` in the file
[privx.yaml](values-overrides/privx.yaml) should be changed to a
valid license value. **NOTE:** If offline licenses are used, then please wait
for product-specific licensing guidance from SSH.

### PrivX Admin user
The values for the following are **mandatory** and need to be set before
installing PrivX in the file [privx.yaml](values-overrides/privx.yaml).

    - privx.admin.username (admin username for PrivX UI login)
    - privx.admin.password (admin password for PrivX UI login)
    - privx.admin.email (admin email for PrivX UI login)

### PrivX Container Custom User ID and Group ID

By default, PrivX containers run under User ID (`uid`) and Group ID (`gid`) `5111`. To run containers under a custom `uid/gid`, customize the following values in `charts/privx/values.yaml`:

    - podSecurityContext.fsGroup (Custom gid)
    - podSecurityContext.runAsUser (Custom uid)
    - securityContext.runAsUser (Custom uid)

## Install PrivX

To install PrivX use the following command:

```
helm install \
    -f values-overrides/privx.yaml \
    --namespace privx \
    privx charts/privx/
```

## Monitoring PrivX with OpenTelemetry

Metric export is disabled by default. To export PrivX metrics to an OpenTelemetry
Collector, configure `privx.telemetry` in your Helm values override file. For
instructions, see [Enabling Metric Export on Kubernetes](https://privx.docs.ssh.com/v46/docs/advanced-configuration/monitoring-privx-with-opentelemetry#enabling-metric-export-on-kubernetes).

# PrivX Version Upgrade
For upgrading privx to the current version, follow the instructions [here](charts/privx/migrations/46/README.md). Review
the release-specific breaking changes before starting the upgrade.
