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





Building an Open Source ML Pipeline: Part 1
Getting Started with our Pipeline — Data Acquisition and Storag
https://towardsdatascience.com/building-an-open-source-ml-pipeline-part-1-5b52d06351d1

Introduction

In this series of articles I’m interested in trying to put together a basic ML pipeline that takes into consideration modern MLOps practices. Naturally at the beginning of these projects we set out with a list of requirements, so what do we want our pipeline to do?

Automatically retrieve data for model training and inference.
Validate data prior to model inference.
Automate hyperparameter searches for our models.
Automate model storage and metric tracking.
Continuous delivery of trained models.
Model monitoring.
Automate model re-training.
Which tools can we use to accomplish these things? I make no claims that this is the best way to do things, but I think it’s not a bad start. We will use [Argo Workflows](https://argoproj.github.io/argo-workflows/) as the backbone for our system. With Argo we can define directed acyclic graphs (DAGS) of operations that will serve us well in setting up our data pipeline. To store our data we will use [Minio](https://min.io/). To validate data we will use [Great Expectations](https://greatexpectations.io/), a python tool for data validation. I’ve previously written an article on combining Argo with Great Expectations that you can find [here](https://towardsdatascience.com/data-validation-with-great-expectations-and-argo-workflows-b8e3e2da2fcc). For hyperparameter optimization we will leverage Argo’s ability to run parallel pipeline steps and to dynamically fan out/in. For model storage and metric tracking we will make use of [MLflow](https://mlflow.org/). As a feature store we will use [Feast](https://feast.dev/). For model monitoring and continuous delivery we will use [Seldon Core](https://github.com/SeldonIO/seldon-core) and lastly, to automate model re-training and to handle other event-based dependencies we will make use of [Argo Events](https://argoproj.github.io/argo-events/). Everything will be deployed on a minikube cluster. I will do my best to talk through the whole process and be transparent about the choices of tools.

2. Getting Started

One of the building blocks of our pipeline is Minio Object Storage. Why Minio? Minio is freely available and incredibly easy to use. Also there’s no reason why you can’t replace Minio here with any cloud object store for your application.

I assume starting off that [minikube](https://minikube.sigs.k8s.io/docs/start/), [kubectl](https://kubernetes.io/docs/tasks/tools/), [argo command line tool](https://github.com/argoproj/argo-workflows/releases/tag/v3.3.1), and [helm](https://helm.sh/docs/intro/install/) are installed. This gives us a starting point to generate all of the kubernetes resources we will need to network together to make an effective ML pipeline.

Let’s start our minikube cluster:

minikube start --cpus 4
My instance has 4 cpus available and about 8 Gb of memory.

Next let’s deploy Minio using the Bitnami helm chart:

kubectl create ns mlops
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm install minio bitnami/minio --namespace mlops
Grab your credentials following the instructions that show in your shell and store them somewhere!

Next let’s set up Argo Workflows. We can do so using their quickstart installation.

kubectl create ns argo 
kubectl apply -n argo -f https://raw.githubusercontent.com/argoproj/argo-workflows/master/manifests/quick-start-postgres.yaml
Now we should have a working install of Argo Workflows.

Get your token for logging in as follows (we’ll need this later):

SECRET=$(kubectl -n argo get sa argo -o=jsonpath='{.secrets[0].name}')
ARGO_TOKEN="Bearer $(kubectl -n argo get secret $SECRET -o=jsonpath='{.data.token}' | base64 --decode)"
echo $ARGO_TOKEN
3. Extract, Transform, Load

OK we have our core tools ready to work on our very basic ETL pipeline. We will grab data from the [OpenAQ](https://openaq.org/#/) API. OpenAQ is a great resource for personal projects and the API can provide air quality data for cities all over the world.

We will organize our data retrieval pipeline into three parts.

Get data in JSON format from OpenAQ API.
Convert data to Pandas Dataframe and impute missing values.
Save Pandas Dataframe as a parquet file and load to Minio bucket.
The scripts for each of these steps are here in the following gists:




Briefly, I make an API call to OpenAQ to get air quality data for the city of Vienna in Austria. This call is for all data from the previous day to the current day. The plan is to make a Cron Workflow that executes our ETL pipeline at night. For transformation, we convert the JSON response to a Pandas Dataframe and drop all rows containing NaN values. Then lastly, during the load portion we upload the data to our Minio instance as a parquet file. Now for the interesting part! Setting up our Argo Workflows CronJob.

4. Argo

Setting up [Cron Workflows](https://argoproj.github.io/argo-workflows/cron-workflows/) is new to me, so I would be interested to hear any feedback. This workflow should run every day at 1 am. Interestingly, when I submit it, I get a message that it will run at 3 am, because of my local offset from UTC.


You can submit this workflow using the Argo command line tool:

argo -n argo cron create ETL.yaml
Going into the Argo UI now we can submit our Cron Job to test it. Hopefully you also see green checks!


Image by Author.
And a file should have been created in our Minio object store.


Image by Author.
So this is the first step of the ML pipeline. Getting the data, running a simple transform on it, and storing it for future use. In the next article I want to set up Argo Events to trigger workflows based on a new file appearing in this Minio bucket! Stay tuned.

Building an Open Source ML Pipeline: Part 2
Event-Driven Data Processing with Argo Events and Argo Workflows.
1. Setting up Argo Events

In order to set up event-driven workflows we need to add another tool to our toolkit, namely [Argo Events](https://argoproj.github.io/argo-events/). Setting up Argo Events can be a bit tricky, but I provide the necessary YAML files to do so on Github [here](https://github.com/lambertsbennett/mlops-odyssey). We will start off with an example from their examples just to make sure that everything is installed correctly. So once you have cloned the repository feel free to take a look at the contents of these manifests. As far as modifications go, you need to replace the base64 encoded credentials in ‘minio-secret.yaml’ with your own in order for the event source to work.

kubectl apply -f argo-events.yaml -n argo
kubectl apply -n argo -f https://raw.githubusercontent.com/argoproj/argo-events/stable/examples/eventbus/native.yaml
kubectl apply -f minio-secret.yaml -n argo
kubectl apply -f minio-event-source-example.yaml -n argo
kubectl apply -f minio-sensor-example.yaml -n argo
You may have noticed that in Argo Workflows there is a tab in the sidebar for events-related things. If you navigate there now you should get an error about the service account not being able to list resources in this category. This is because the default Argo Workflows role does not consider Argo Events. To fix this run:

kubectl apply -f argo-role.yaml -n argo
Now when you navigate to the events tab you should see something similar to this. This is our example eventsource -> sensor -> trigger set up. When we drop a file in our ‘openaq’ bucket it triggers a whalesay workflow that prints the filename of the uploaded file.


Our example event source outlined in the Argo UI. Image by Author.
That was a lot of YAML, so let’s take a step back and talk about how Argo Events works and what each file is doing. Argo events works by connecting ‘[Event Sources](https://argoproj.github.io/argo-events/concepts/event_source/)’ with ‘[Sensors](https://argoproj.github.io/argo-events/concepts/sensor/)’ that contain ‘[Triggers](https://argoproj.github.io/argo-events/concepts/trigger/)’. Event sources consume events from external sources. In our case our event source is consuming notifications generated by Minio when a file is put into the ‘openaq’ bucket. Sensors listen to specific event sources and define what should happen when an event occurs (this is the Trigger and in our case we deploy an Argo Workflow). Argo Events is really a cool framework here we are using Minio as an event source, but it could just as easily be a Kafka topic or a Redis pubsub event.


Image from https://argoproj.github.io/argo-events/.
We need to define our event source and sensor with a trigger template. To test I used the example event source and sensor files from the [Argo Events Github page](https://github.com/argoproj/argo-events/tree/master/examples). At first there were some problems, but I opened a Github issue and it was resolved within a couple of days. Really impressive response time from the team! Now if you port forward and access the Minio bucket, you can upload a file and you should see the example event in action.

We will come back to Argo Events and defining our preprocessing templates, but first we need to generate an expectation suite for data validation. For this we will use Great Expectations. I’ve written an article previously about using Great Expectations with Argo Workflows and a lot of this will be lifted from [there](https://towardsdatascience.com/data-validation-with-great-expectations-and-argo-workflows-b8e3e2da2fcc).

2. Generating an Expectation Suite in Argo Workflows

In order to generate our expectation suite we need to pull representative data from the OpenAQ API. In order to do this we will grab data as far back as the API allows and then generate our expectation suite. This data should in principle be the same data we use to train our models, so I will save the data into our Minio ‘data lake’ for future use. We can make use of Hera to generate a workflow for this, which makes life a lot nicer. Also we can make use of our extract and transform functions from [part 1](https://towardsdatascience.com/building-an-open-source-ml-pipeline-part-1-5b52d06351d1) with a little bit of modification. A future to-do here is to parametrize the extract function, so that we don’t need to hardcode in start and end dates for the API call. We need to create two more Minio buckets for our data validation efforts, because we don’t want to trigger our Argo Events pipeline when we upload Great Expectations files. I created a bucket called ‘validation’ and one called ‘train’. We will store our Great Expectations suite in ‘validation’ and the raw data in ‘train’. When all is said and done the code to generate expectations from OpenAQ data looks as follows:


Here we are making use of Argo Workflow’s ability to run parallel tasks by defining the order of our tasks in the lines:

extract_task >> ge_task
extract_task >> store_task
Before running the code, make sure you are port-forwarding the Argo server on localhost:2746 and Minio at localhost:9000. After submitting you should be able to see a successful pipeline run in the Argo UI:


Image by Author.
3. Setting up our Event-driven pipeline.

In the final iteration of this pipeline, we would like to be able to trigger model re-training based on model metrics. For this I think the most flexible option is creating a webhook event source. This means that we can trigger an argo workflow using an http request. Briefly, our workflow will look like this:

Upon an http trigger, retrieve historical OpenAQ data.
Transform data into tabular format.
Generate an expectation suite for the retrieved data.
Store raw data in our ‘train’ Minio bucket.
From there we can set up a Minio event source that will trigger a model training pipeline. This we will cover in the next article!

To avoid having to write our pipeline in YAML, we will make use of an Argo Workflows CRD, the Workflow Template. We can define workflow templates using [Hera](https://github.com/argoproj-labs/hera-workflows) in Python and then reference the workflow template in our Argo Events definition.

Switching from a Workflow to a Workflow Template in Hera is very easy. Below is the entire code for completeness, but I will highlight the specific changes.


The changes occur in the imports and in lines 180–181.

ws = WorkflowTemplateService(host="https://localhost:2746", verify_ssl=False, token=TOKEN)
w = WorkflowTemplate("generate-expectations", ws, namespace="argo")
Now all that is left is to define our webhook to submit this workflow template whenever it receives a post request.

First let’s define our webhook event source.


Here we create a webhook called retrain that is exposed at the endpoint /retrain and on port 12000. Next let’s create our sensor:


You can see here that we make use of the workflow template we created earlier through the use of the “templateRef” field. If we kubectl apply these two files we then should have a ready to go eventsource + sensor pair.

Next to test the set up port-forward the eventsource pod.

kubectl -n argo port-forward webhook-eventsource-{randomstring} 12000:12000
We can then simply test it by sending a post request to our pod at the /retrain endpoint. One interesting thing that I learned is that I had to include dummy data in order for the workflow to trigger correctly, even though it has no parameters.

curl -d '{"dummy":"dummy"}' -H "Content-Type: application/json" -X POST http://localhost:12000/retrain
Now we have a set up where we can set off our pipeline in an event-driven manner. We will continue to build up our pipeline in the same way. In the next article we will focus on the model training process and how we can couple Argo Workflows with MLflow for model training, experiment tracking, and model storage.

<h2 id="w12" style="box-sizing: border-box; margin-top: 2.25rem; margin-bottom: 0px; font-weight: 600; line-height: 1.25; font-size: 1.75rem; color: rgb(50, 50, 93); font-family: proxima-nova, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">Argo vs Airflow: Summary</h2><figure class="wp-block-table" style="box-sizing: border-box; display: block; margin-top: 1.25rem !important; margin-right: 0px; margin-bottom: 1rem; margin-left: 0px; overflow-x: auto; color: rgb(50, 50, 93); font-family: proxima-nova, sans-serif; font-size: 18px; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: left; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;">

Feature | Argo | Airflow
-- | -- | --
Workflow Definition Language | YAML | Python
Fault-Tolerant Scheduling | No | No
Low Latency Scheduler | Yes | Yes
Highly Parallel | Yes | No
Third-Party Integrations | No | Yes
Dynamic Workflows | Yes | No
Event-Driven Workflows | Yes | No
Parameterized Workflows | Yes | No
Kubernetes Interaction | Yes | No

<figcaption style="box-sizing: border-box; display: block; text-align: center; margin-bottom: 0.5rem; padding: 0px 0.5rem; width: 756px;">Argo vs Airflow</figcaption></figure><br class="Apple-interchange-newline">
