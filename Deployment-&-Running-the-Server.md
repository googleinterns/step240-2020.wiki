## Prerequisites
* Maven is installed on the machine
* Using Google Cloud Shell or have access to <code>gcloud</code> commands.
* Have access to an account authorised to deploy on GCP.

## Setup
Authenticate your account using <code>gcloud auth login</code> (optional)

## Run server locally
* Create a clean build of the application using <code>mvn clean package</code>.
* Run server with <code>java -jar target/dashboard-VERSIONNUMBER.jar</code>

## Deploy
**Having an authenticated account is mandatory to deploy**.

### Automated Deployment
* Navigate to the top-level folder and run <code>deploy.sh</code>. This script **creates a build**, **sets project ID** in gcloud and **authenticates your account** before deploying via gcloud.

### Manual Deployment
* Create a clean build of the application using <code>mvn clean package</code>.
* Set project ID with <code>gcloud config set project llvm-build-dashboard</code>.
* Deploy with <code>gcloud app deploy target/dashboard-VERSIONNUMBER.jar</code>