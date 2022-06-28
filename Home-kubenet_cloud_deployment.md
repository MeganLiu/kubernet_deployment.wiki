Welcome to the kubernet_deployment wiki!

Kubernetes in the Cloud
Introduction to Kubernetes on Cloud Providers
Microsoft Azure [here](https://github.com/marcel-dempers/docker-development-youtube-series/blob/master/kubernetes/cloud/azure/getting-started.md)
Digital Ocean [here](https://github.com/marcel-dempers/docker-development-youtube-series/blob/master/kubernetes/cloud/digitalocean/getting-started.md)
Linode Cloud [here](https://github.com/marcel-dempers/docker-development-youtube-series/blob/master/kubernetes/cloud/linode/getting-started.md)
Amazon Web Services [here](https://github.com/marcel-dempers/docker-development-youtube-series/blob/master/kubernetes/cloud/amazon/getting-started.md)
Google Cloud [here](https://github.com/marcel-dempers/docker-development-youtube-series/blob/master/kubernetes/cloud/google/getting-started.md)


What is Airflow?
Argo vs Airflow: Airflow
Image Source: [www.en.wikipedia.org](https://en.wikipedia.org/wiki/Apache_Airflow)
Apache [Airflow](https://airflow.apache.org/) is a well-known open-source Automation and Workflow Management platform for Authoring, Scheduling, and Monitoring workflows. Starting in October 2014 at [Airbnb](https://www.airbnb.co.in/), Airflow joined the Apache Incubator program in 2016 and it has been gaining popularity ever since.

Airflow allows organizations to write workflows as [Directed Acyclic Graphs](https://airflow.apache.org/docs/apache-airflow/stable/concepts/dags.html) (DAGs) in a standard Python programming language, ensuring anyone with minimal knowledge of the language can deploy one. Each DAG contains nodes and connectors, and nodes connect to other nodes via connectors to generate a dependency tree. Airflow helps organizations to schedule their tasks by specifying the plan and frequency of flows. Airflow also provides an interactive interface along with a bunch of different tools to monitor workflows in real-time.

**Apache Airflow has gained a lot of popularity among organizations dealing with significant amounts of Data Collection, Processing, and Analysis.** Each IT expert has a different job or workflow to perform, right from collecting data from other sources to processing it, uploading, and creating reports. There are many tasks that experts need to perform manually on a daily basis. Airflow triggers automatic workflow and reduces the time and effort required for collecting data from various sources, processing it, uploading it, and finally creating re



Quick Start[¶](https://argo-cd.readthedocs.io/en/stable/#quick-start)

kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
Follow our [getting started guide](https://argo-cd.readthedocs.io/en/stable/getting_started/). Further user oriented [documentation](https://argo-cd.readthedocs.io/en/stable/user-guide/) is provided for additional features. If you are looking to upgrade ArgoCD, see the [upgrade guide](https://argo-cd.readthedocs.io/en/stable/operator-manual/upgrading/overview/). Developer oriented [documentation](https://argo-cd.readthedocs.io/en/stable/developer-guide/) is available for people interested in building third-party integrations.

How it works[¶](https://argo-cd.readthedocs.io/en/stable/#how-it-works)
Argo CD follows the GitOps pattern of using Git repositories as the source of truth for defining the desired application state. Kubernetes manifests can be specified in several ways:

[kustomize](https://kustomize.io/) applications
[helm](https://helm.sh/) charts
[jsonnet](https://jsonnet.org/) files
Plain directory of YAML/json manifests
Any custom config management tool configured as a config management plugin
Argo CD automates the deployment of the desired application states in the specified target environments. Application deployments can track updates to branches, tags, or pinned to a specific version of manifests at a Git commit. See [tracking strategies](https://argo-cd.readthedocs.io/en/stable/user-guide/tracking_strategies/) for additional details about the different tracking strategies available.