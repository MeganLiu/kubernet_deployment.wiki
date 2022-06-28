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