# Helm in Kubernetes

A beginner-friendly guide to Helm, using two practical examples:
**Apache (HTTPD)** and a **Django NotesApp**.

------------------------------------------------------------------------

## 1. What is Helm?

Helm is a **package manager for Kubernetes**. It helps you install,
configure, update, and manage Kubernetes applications without manually
maintaining lots of separate YAML files.

Think about installing software on your computer:

-   Without a package manager, you may need to download files, configure
    them, and install dependencies yourself.
-   With a package manager, you provide one command and it handles the
    installation.

Helm brings a similar experience to Kubernetes.

For example, a web application may need:

-   A Deployment to create Pods.
-   A Service to provide stable network access to those Pods.
-   An Ingress to route external HTTP traffic.
-   ConfigMaps or Secrets for configuration.

You could create and maintain each YAML file yourself. With Helm, you
package these Kubernetes resources into a **Chart** and manage them
together.

**Important:** Helm does not replace Kubernetes. Helm prepares and
submits Kubernetes resource definitions; Kubernetes creates and runs the
actual resources.

## 2. Why do we need Helm?

Imagine that you manage three environments:

-   Development
-   Testing
-   Production

Your application needs two replicas in development, three in testing,
and five in production.

Without Helm, you might maintain three almost-identical sets of YAML
files. When the image version changes, you must remember to update each
set.

With Helm, you can use one Chart and change its values for each
environment.

This makes application deployment:

-   More consistent.
-   Easier to repeat.
-   Easier to update.
-   Easier to roll back.
-   Easier to share with other developers.

## 3. Important Helm terminology

### Chart

A **Chart** is a package containing the files and templates needed to
deploy an application on Kubernetes.

Real-world analogy: a cake recipe. The recipe contains the instructions
and ingredients; the final cake is what you produce by following it.

A Helm Chart contains the instructions and configuration for Kubernetes
resources.

### Release

A **Release** is an installed instance of a Chart.

For example, you can install the same Apache Chart twice:

``` bash
helm install apache-dev ./apache-helm
helm install apache-test ./apache-helm
```

Here:

-   `apache-helm` is the Chart.
-   `apache-dev` is one Release.
-   `apache-test` is another Release.

The two releases are separate installations and can have different
configurations.

Real-world analogy: a Chart is a recipe, while each Release is a cake
made using that recipe.

### Values

`values.yaml` contains configurable settings for a Chart.

For example:

``` yaml
replicaCount: 2

image:
  repository: httpd
  tag: latest
```

You can change the number of replicas or the image without rewriting the
entire Deployment template.

### Templates

The `templates/` directory contains Kubernetes YAML templates. Helm
combines these templates with the values to generate normal Kubernetes
YAML.

For example:

``` yaml
replicas: {{ .Values.replicaCount }}
```

If `values.yaml` contains `replicaCount: 2`, Helm renders:

``` yaml
replicas: 2
```

### Repository

A Helm repository is a place where packaged Charts can be stored and
shared. It is similar to an application package repository.

You can also work with a Chart stored locally in your project directory.

## 4. Understanding a Helm Chart's folder structure

A typical Chart created with `helm create` looks like this:

``` text
my-chart/
├── Chart.yaml
├── values.yaml
├── charts/
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── _helpers.tpl
    └── tests/
```

What each part means:

  -----------------------------------------------------------------------
  File or directory                   Purpose
  ----------------------------------- -----------------------------------
  `Chart.yaml`                        Chart name, version, and
                                      application version information

  `values.yaml`                       Default configuration values

  `templates/`                        Kubernetes YAML templates

  `charts/`                           Dependency Charts, when the Chart
                                      uses them

  `_helpers.tpl`                      Reusable template helpers, such as
                                      names and labels

  `tests/`                            Optional Helm test resources
  -----------------------------------------------------------------------

A Chart can have more or fewer files depending on the application.

### Chart.yaml example

``` yaml
apiVersion: v2
name: apache-helm
description: A Helm chart for Apache
type: application
version: 0.1.0
appVersion: "2.4"
```

Two version fields are especially important:

-   `version`: the version of the Helm Chart itself. Increase it when
    you change the Chart.
-   `appVersion`: the version of the application that the Chart deploys.
    It is informational unless your templates use it.

For example, you may update the Chart's configuration without changing
the Apache application version.

## 5. How Helm works

The basic workflow is:

1.  You create or obtain a Chart.
2.  You configure `values.yaml`.
3.  Helm reads the templates and values.
4.  Helm renders the templates into Kubernetes YAML.
5.  Helm submits the generated resources to the Kubernetes API.
6.  Kubernetes creates and manages the resources.

The relationship looks like this:

``` text
Chart
  |
  +-- Chart.yaml
  +-- values.yaml
  +-- templates/
          |
          v
    Helm renders templates
          |
          v
    Kubernetes YAML
          |
          v
    Kubernetes API
          |
          v
    Deployments, Pods, Services, Ingress
```

## 6. Essential Helm commands

Run these commands from the directory containing your Chart, unless the
command specifies another path.

### Create a new Chart

``` bash
helm create my-chart
```

This creates a starter Chart with example templates and values.

### Install a Chart

``` bash
helm install my-release .
```

-   `my-release` is the Release name.
-   `.` means the Chart in the current directory.

You can also install a Chart from another directory:

``` bash
helm install my-release ./my-chart
```

### List installed releases

``` bash
helm list
```

List releases in a particular namespace:

``` bash
helm list -n my-namespace
```

### Check release details

``` bash
helm status my-release
```

With a namespace:

``` bash
helm status my-release -n my-namespace
```

### Upgrade a release

After changing `values.yaml` or a template, apply the changes:

``` bash
helm upgrade my-release .
```

Helm updates the existing Release instead of creating a second Release.

### Install or upgrade with one command

``` bash
helm upgrade --install my-release .
```

This is useful in scripts and repeatable deployment workflows:

-   If the Release does not exist, Helm installs it.
-   If the Release exists, Helm upgrades it.

### See release history

``` bash
helm history my-release
```

This shows the revisions created by installations and upgrades.

### Roll back a release

``` bash
helm rollback my-release 1
```

This rolls the Release back to revision `1`. Use the revision number
shown by `helm history`.

Real-world scenario: you deploy a new version of your application, but
it causes a problem. You can roll back to a previous working revision.

### Validate a Chart

``` bash
helm lint .
```

This checks a Chart for common issues. It does not prove that the
application itself will run correctly.

### Preview generated Kubernetes YAML

``` bash
helm template my-release .
```

This renders the templates locally. It does not install anything into
the cluster.

Use it to inspect what Helm will generate before installing or
upgrading.

### Package a Chart

``` bash
helm package .
```

This creates a versioned `.tgz` package of the Chart. It is useful when
sharing or distributing Charts.

## 7. Example 1: Deploy Apache using Helm

Our first example deploys Apache HTTP Server using the official
container image `httpd`.

### Step 1: Create the Chart

From your Kubernetes learning repository:

``` bash
cd ~/Kubernetes/Helm
helm create apache-helm
cd apache-helm
```

Helm creates the Chart structure and starter templates.

### Step 2: Understand the values

Open `values.yaml` and configure the important values:

``` yaml
replicaCount: 2

image:
  repository: httpd
  pullPolicy: IfNotPresent
  tag: latest

service:
  type: ClusterIP
  port: 80
```

What these settings mean:

-   `replicaCount: 2`: ask Kubernetes to run two Apache Pods.
-   `image.repository: httpd`: use the Apache HTTP Server image.
-   `image.tag: latest`: use the `latest` image tag.
-   `service.type: ClusterIP`: expose the Service inside the cluster.
-   `service.port: 80`: make the Service listen on port 80.

The Chart's templates use these values to create Kubernetes resources.

### Step 3: Validate and preview

``` bash
helm lint .
helm template apache-release .
```

`helm lint` checks the Chart. `helm template` shows the Kubernetes YAML
that Helm generates.

### Step 4: Install Apache

Make sure your Kubernetes cluster is running, then run:

``` bash
helm install apache-release .
```

Check the Release:

``` bash
helm list
helm status apache-release
```

Check the Kubernetes resources:

``` bash
kubectl get deployments
kubectl get pods
kubectl get services
```

You should see a Deployment managing two Apache Pods.

### Step 5: Change the number of replicas

Suppose your website receives more traffic and you want three Apache
Pods.

Change this in `values.yaml`:

``` yaml
replicaCount: 3
```

Apply the change:

``` bash
helm upgrade apache-release .
```

Check the Pods:

``` bash
kubectl get pods
```

Kubernetes should work towards the new desired count of three replicas.

**Real-world meaning:** You changed the desired capacity of your Apache
application by changing one configuration value and upgrading the
Release.

### Step 6: Review history and roll back

``` bash
helm history apache-release
```

If the latest upgrade causes a problem, find the previous working
revision and roll back:

``` bash
helm rollback apache-release 1
```

Use the actual revision number from your history output.

## 8. Example 2: Deploy the Django NotesApp using Helm

The second example is more realistic because the application needs more
than one Kubernetes resource.

Our NotesApp uses:

-   A Django application container.
-   A Deployment to manage Django Pods.
-   A Service to provide stable access to the Pods.
-   An Ingress to route HTTP traffic using the hostname `apps.test`.
-   Database environment variables so Django can connect to MySQL.

In the learning setup, the database host is configured as `192.168.49.1`
on port `3306`. This is an external-to-the-Pod database endpoint in the
example; it does not mean Helm automatically creates a MySQL database.

### Step 1: Create or open the Chart

The learning Chart is located at:

``` bash
cd ~/Kubernetes/Helm/notes-app-helm
```

Its structure includes:

``` text
notes-app-helm/
├── Chart.yaml
├── values.yaml
├── charts/
└── templates/
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── serviceaccount.yaml
    ├── _helpers.tpl
    └── tests/
```

### Step 2: Configure values.yaml

The important application settings look like this:

``` yaml
replicaCount: 2

image:
  repository: mudasirirshad/notes-app-k8s
  pullPolicy: IfNotPresent
  tag: latest

container:
  name: notes-app
  port: 8080

command:
  - python
  - manage.py
  - runserver
  - "0.0.0.0:8080"

database:
  name: test_db
  user: root
  password: root
  host: "192.168.49.1"
  port: "3306"

service:
  type: ClusterIP
  port: 8080

ingress:
  enabled: true
  className: nginx
  hosts:
    - host: apps.test
      paths:
        - path: /
          pathType: Prefix
  tls: []
```

Explanation:

  -----------------------------------------------------------------------
  Value                               Meaning
  ----------------------------------- -----------------------------------
  `replicaCount`                      Number of Django Pods desired

  `image.repository`                  Docker image containing the
                                      NotesApp

  `container.port`                    Port on which Django listens inside
                                      the container

  `command`                           Command used to start Django

  `database.*`                        Database connection settings passed
                                      to the container

  `service.port`                      Port exposed by the Kubernetes
                                      Service

  `ingress.enabled`                   Whether Helm should create an
                                      Ingress

  `ingress.hosts`                     Hostname and URL path used to reach
                                      the application
  -----------------------------------------------------------------------

**Security note:** The database password above is only a learning
example. For real deployments, store passwords in Kubernetes Secrets
rather than committing plain-text passwords to `values.yaml` or Git.

### Step 3: Understand the Deployment template

The Deployment template uses values to create Django Pods.

A simplified example:

``` yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "notes-app-helm.fullname" . }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "notes-app-helm.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "notes-app-helm.selectorLabels" . | nindent 8 }}
    spec:
      containers:
        - name: {{ .Values.container.name }}
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          ports:
            - containerPort: {{ .Values.container.port }}
```

Important template expressions:

-   `.Values.replicaCount` reads `replicaCount` from `values.yaml`.
-   `.Values.image.repository` reads the image repository.
-   `.Values.container.port` reads the container port.
-   `include "notes-app-helm.fullname" .` calls a helper that generates
    a consistent resource name.
-   `nindent` adds indentation and a newline so generated YAML remains
    correctly formatted.

The full template also supplies the Django command and database
environment variables.

### Step 4: Understand the Service template

A Service gives the Pods a stable network address.

Simplified template:

``` yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "notes-app-helm.fullname" . }}
spec:
  type: {{ .Values.service.type }}
  selector:
    {{- include "notes-app-helm.selectorLabels" . | nindent 4 }}
  ports:
    - port: {{ .Values.service.port }}
      targetPort: {{ .Values.container.port }}
      protocol: TCP
```

The most important part is the **selector**.

The Service selector must match the labels on the Pods created by the
Deployment. This is how Kubernetes knows which Pods should receive
traffic.

Think of a Service as a receptionist:

-   The Service receives a request.
-   It looks for Pods with matching labels.
-   It forwards the request to one of those Pods.

If the selector is missing or does not match the Pod labels, the Service
cannot route traffic to the Pods.

Also understand the two ports:

-   `port`: the port clients use to access the Service.
-   `targetPort`: the port on the destination container.

In this example, both are `8080`.

### Step 5: Understand the Ingress template

Ingress provides HTTP routing from outside the cluster to a Kubernetes
Service.

Simplified example:

``` yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "notes-app-helm.fullname" . }}
spec:
  ingressClassName: {{ .Values.ingress.className }}
  rules:
    {{- range .Values.ingress.hosts }}
    - host: {{ .host | quote }}
      http:
        paths:
          {{- range .paths }}
          - path: {{ .path }}
            pathType: {{ .pathType }}
            backend:
              service:
                name: {{ include "notes-app-helm.fullname" $ }}
                port:
                  number: {{ $.Values.service.port }}
          {{- end }}
    {{- end }}
{{- end }}
```

The condition means Helm creates the Ingress only when `ingress.enabled`
is `true`.

The `apps.test` hostname is routed to the NotesApp Service on port
`8080`.

Ingress requires an Ingress controller, such as the NGINX Ingress
controller. Creating an Ingress resource alone does not provide the
controller that handles the traffic.

### Step 6: Validate and preview the Chart

From the Chart directory:

``` bash
helm lint .
helm template notes-app .
```

Check the generated Deployment, Service, and Ingress YAML.

Look for:

-   The expected image.
-   The correct container port.
-   The expected replica count.
-   The database environment variables.
-   A Service selector matching the Pod labels.
-   An Ingress backend pointing to the correct Service and port.

### Step 7: Install the NotesApp Release

Make sure Minikube is running:

``` bash
minikube status
kubectl get nodes
```

Enable the Ingress add-on if you plan to use Ingress:

``` bash
minikube addons enable ingress
```

Install the Chart in a namespace:

``` bash
helm install notes-app . \
  --namespace notes-app-helm \
  --create-namespace
```

A namespace keeps the application's Kubernetes resources grouped
together.

### Step 8: Check the resources

``` bash
helm list -n notes-app-helm
helm status notes-app -n notes-app-helm

kubectl get all -n notes-app-helm
kubectl get ingress -n notes-app-helm
```

You should see the Deployment, Pods, and Service. If Ingress is enabled
and configured, you should also see the Ingress resource.

### Step 9: Access the application with port-forwarding

Port-forwarding is a simple way to test a Service from your local
computer:

``` bash
kubectl port-forward -n notes-app-helm \
  service/notes-app-notes-app-helm 8082:8080
```

Then open:

``` text
http://localhost:8082
```

The command maps local port `8082` to Service port `8080` inside
Kubernetes.

Keep the terminal running while you use the port-forward connection.

If your Service has a different name, use the name shown by:

``` bash
kubectl get services -n notes-app-helm
```

### Step 10: Access through Ingress

For the hostname `apps.test` to work, your local machine must resolve
that hostname to the Minikube IP, and the Ingress controller must be
running.

Get the Minikube IP:

``` bash
minikube ip
```

Add a hosts-file entry on your Linux machine using the IP returned by
Minikube:

``` text
MINIKUBE_IP apps.test
```

For example, if Minikube returns `192.168.49.2`, the entry would be:

``` text
192.168.49.2 apps.test
```

Edit the hosts file with administrator permissions:

``` bash
sudo nano /etc/hosts
```

Then open:

``` text
http://apps.test
```

If it does not work, check the Ingress controller, Ingress resource,
Service selector, Service endpoints, and application logs.

### Step 11: Upgrade the NotesApp

For example, change the replica count in `values.yaml` from two to
three:

``` yaml
replicaCount: 3
```

Apply the change:

``` bash
helm upgrade notes-app . -n notes-app-helm
```

Check the Deployment:

``` bash
kubectl get deployments -n notes-app-helm
kubectl get pods -n notes-app-helm
```

Helm updates the existing Release using the new configuration.

### Step 12: View history and roll back

``` bash
helm history notes-app -n notes-app-helm
```

If an upgrade causes a problem, choose a previous working revision from
the history and roll back:

``` bash
helm rollback notes-app 1 -n notes-app-helm
```

Replace `1` with the revision you want to restore.

## 9. Understanding Helm template syntax

Helm templates use the Go template language, with Helm-specific
functions.

These are common expressions you will see:

  Expression               Meaning
  ------------------------ ---------------------------------------------------
  `.Values.replicaCount`   Read a value from `values.yaml`
  `.Chart.Name`            Read the Chart name from `Chart.yaml`
  `.Release.Name`          Read the installed Release name
  `include`                Run a named helper template
  `quote`                  Put a value inside quotation marks
  `toYaml`                 Convert a value into YAML
  `toJson`                 Convert a value into JSON
  `nindent 4`              Add a newline and indent by four spaces
  `range`                  Loop through a list or map
  `if`                     Render a section only when a condition is true
  `with`                   Set the current context to a value when it exists
  `$`                      Refer to the root template context

Example:

``` yaml
replicas: {{ .Values.replicaCount }}
```

If the value is `3`, the generated Kubernetes YAML becomes:

``` yaml
replicas: 3
```

### Why do templates contain `{{ }}`?

The double curly braces mark instructions that Helm evaluates.

They are not sent to Kubernetes as template expressions. Helm replaces
them with actual values before submitting the final YAML.

## 10. Common problems and how to troubleshoot them

### Problem 1: Chart directory not found

Command:

``` bash
helm install notes-app ./notes-app
```

Possible reason: the `notes-app` directory does not exist relative to
your current directory.

Check:

``` bash
pwd
ls
```

If you are already inside the Chart directory, use:

``` bash
helm install notes-app .
```

The dot means the current directory.

### Problem 2: Kubernetes cluster is unreachable

Check:

``` bash
minikube status
kubectl get nodes
```

If Minikube is stopped, start it:

``` bash
minikube start
```

Helm needs access to a working Kubernetes cluster to install or upgrade
a Release.

### Problem 3: Service has no selector

An error such as:

``` text
Service is defined without a selector
```

means the Service does not specify which Pods should receive its
traffic.

Check:

``` bash
kubectl get service SERVICE_NAME -n NAMESPACE -o yaml
kubectl get pods -n NAMESPACE --show-labels
```

Make sure the Service selector matches the labels on the Pods.

### Problem 4: Service cannot reach the Pods

Check:

``` bash
kubectl describe service SERVICE_NAME -n NAMESPACE
kubectl get endpoints SERVICE_NAME -n NAMESPACE
```

If there are no endpoints, check the Service selector and Pod labels.

Also confirm that the Service `targetPort` matches the port on which the
application listens.

### Problem 5: Pods are not starting

Check:

``` bash
kubectl get pods -n NAMESPACE
kubectl describe pod POD_NAME -n NAMESPACE
kubectl logs POD_NAME -n NAMESPACE
```

These commands help identify image-pull problems, configuration errors,
failed health checks, and application startup errors.

### Problem 6: Ingress does not open the application

Check:

``` bash
kubectl get ingress -n NAMESPACE
kubectl describe ingress INGRESS_NAME -n NAMESPACE
kubectl get pods -n ingress-nginx
minikube ip
```

Confirm that:

-   The Ingress controller is running.
-   The hostname resolves to the Minikube IP.
-   The Ingress points to the correct Service.
-   The Service has matching Pod endpoints.

### Problem 7: Helm upgrade does not apply the expected configuration

Preview the rendered resources:

``` bash
helm template RELEASE_NAME .
```

Then check the installed Release:

``` bash
helm get values RELEASE_NAME -n NAMESPACE
helm get manifest RELEASE_NAME -n NAMESPACE
```

Remember that changing `values.yaml` on disk does not automatically
change the running application. You must run `helm upgrade`.

## 11. Useful commands reference

  --------------------------------------------------------------------------------------
  Task                                Command
  ----------------------------------- --------------------------------------------------
  Create a Chart                      `helm create CHART_NAME`

  Install                             `helm install RELEASE_NAME CHART_PATH`

  List releases                       `helm list`

  Check release                       `helm status RELEASE_NAME`

  Upgrade                             `helm upgrade RELEASE_NAME CHART_PATH`

  Install or upgrade                  `helm upgrade --install RELEASE_NAME CHART_PATH`

  Show history                        `helm history RELEASE_NAME`

  Roll back                           `helm rollback RELEASE_NAME REVISION`

  Validate Chart                      `helm lint .`

  Render templates                    `helm template RELEASE_NAME .`

  Package Chart                       `helm package .`

  Show release values                 `helm get values RELEASE_NAME`

  Show installed manifest             `helm get manifest RELEASE_NAME`

  Uninstall Release                   `helm uninstall RELEASE_NAME`
  --------------------------------------------------------------------------------------

For namespaced releases, add `-n NAMESPACE` to the relevant commands.

## 12. Important things to remember

1.  **Chart and Release are different.** A Chart is the package; a
    Release is an installed instance of that package.
2.  **`values.yaml` contains configuration.** Templates read those
    values to generate Kubernetes YAML.
3.  **Helm does not replace Kubernetes.** Kubernetes still creates and
    manages Deployments, Pods, Services, and Ingress resources.
4.  **A Service selector must match Pod labels.** Otherwise, the Service
    cannot find the Pods.
5.  **A Service port and container port are not necessarily the same.**
    `port` is the Service port; `targetPort` is where traffic is sent in
    the Pod.
6.  **Ingress needs an Ingress controller.** An Ingress resource by
    itself does not process incoming traffic.
7.  **Validate before installing.** Use `helm lint .` and
    `helm template RELEASE_NAME .`.
8.  **Use upgrades to apply changes.** Editing `values.yaml` alone does
    not update a running Release.
9.  **Use history and rollback for recovery.** Helm keeps Release
    revisions that can help restore a previous configuration.
10. **Protect credentials.** Use Kubernetes Secrets or an appropriate
    secret-management system instead of committing passwords to Git.

------------------------------------------------------------------------

## 13. Practice checklist

Use this checklist to confirm that you understand the topic:

-   [ ] Explain the difference between a Chart and a Release.
-   [ ] Identify `Chart.yaml`, `values.yaml`, and `templates/`.
-   [ ] Create a Chart using `helm create`.
-   [ ] Change Apache replicas from two to three.
-   [ ] Install a Chart and inspect its Kubernetes resources.
-   [ ] Explain how a Deployment creates Pods.
-   [ ] Explain how a Service selector finds Pods.
-   [ ] Explain the difference between `port` and `targetPort`.
-   [ ] Explain how Ingress routes traffic to a Service.
-   [ ] Validate a Chart using `helm lint`.
-   [ ] Preview resources using `helm template`.
-   [ ] Upgrade a Release after changing values.
-   [ ] View Release history and roll back to an earlier revision.
-   [ ] Package a Chart using `helm package`.

**The main idea:** Helm lets you define how an application should be
deployed once, configure it through values, and manage its installation
and updates as a Release. Apache demonstrates the basic workflow;
NotesApp demonstrates how Helm manages several connected Kubernetes
resources as one application.
