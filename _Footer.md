# Ceres Onboarding

## Welcome to the Ceres onboarding page!

The main objective of this page is to onboard new devs onto the Ceres project. To become a productive Ceres dev, you're going to want to go through the following steps.

## Index
1. [Request Access To Development Resources](https://github.com/racker/ceres/wiki#request-access-to-development-resources)
2. [Request Access to Metrics Environments](https://github.com/racker/ceres/wiki#request-access-to-metrics-environments)
3. [Setup Your Dev Environment](https://github.com/racker/ceres/wiki/_Footer/_edit#setup-your-dev-environment)
4. [The Future](https://github.com/racker/ceres/wiki/_Footer/_edit#the-future)
5. [References Links](https://github.com/racker/ceres/wiki/_Footer/_edit#references-links)
6. [Useful Resources](https://github.com/racker/ceres/wiki/_Footer/_edit#useful-resources)


## Request Access To Development Resources

To gain access to the Development Resources one needs to be part of Microsoft Teams Group “monitoring-devs”.

### GitHub

The majority of your work will take place on GitHub. To ensure you can access the required repositories you will need to follow these steps:

1. [Enable 2FA](https://help.github.com/en/github/authenticating-to-github/configuring-two-factor-authentication)
2. Add your GitHub.com Username to [Rackspace Identity](https://identity.rackspace.corp/ManageYourAttributes).
3. Per the first section of this document another team member should have already invited you to the required org/teams. If you cannot access anything reach out in the monitoring-devs Teams channel for assistance.

### JIRA

Our project is on this [link](https://jira.rax.io/secure/RapidBoard.jspa?rapidView=4277&projectKey=CERES&selectedIssue=CERES-421). If you do not have access to the project. Feel free to ping on Teams Group.

### Rackspace Cloud

The later steps of this guide will require you to use your personal Rackspace Cloud account.
Once you have connected to Rackspace's VPN you will be able to view [this article](https://one.rackspace.com/display/TeamZ/Internal+Cloud+Account+Request+Process) which describes the process to create your account and have it classified as an internal account (so you do not get charged). Use the below details in the billing ticket and mention the ticket number in the monitoring-devs Slack channel so it can potentially be expedited.

_Subject: Racker Plan Discount_

_Body: Hello, I am a new racker and have created this account for my own use. Can you please apply the 00 Racker Plan Discount?_
_Thanks_

_It is best to complete this now as you may have to wait a while for the internal classification request to be processed._
_WARNING: Never create RedHat servers. These include a license fee that will hit you immediately; creating a small number of these in a short time can put you over the 00 usage limit. Generally, these will not be an option on Racker accounts, but it is good to remember this when using service accounts as well._

## Request Access to Metrics Environments

* Request one of the GCP Admins (Brandon, Nick, Shawn, or Terry) to create a GCP user for you on admin.google.com in the monplat.rackspace.net OU and email your login credentials to you.
* Request one of them adds your new login to the appropriate developer group (Ceres Developers in this case.

Access these via [https://console.cloud.google.com](https://console.cloud.google.com)

Note that if you are already logged into your Google account each additional account you log in with will receive a new id. 

For example, if your sign into Google Cloud using your Rackspace SSO after you have already signed into Google using your account, you can instead access the GKE project directly using [https://console.cloud.google.com?authuser=1](https://console.cloud.google.com?authuser=1) as the link. In this case, **authuser=1** relates to your Rackspace sign-on and **authuser=0** or excluding that parameter will relate to your account. Due to this, it can be a good idea to use [https://console.cloud.google.com?authuser=1](https://console.cloud.google.com?authuser=1) as your bookmark.

### System Requirements

1. [Docker](https://docs.docker.com/get-docker/) - 19.03.0+
2. [Maven](https://maven.apache.org/download.cgi) - 3.6.x
3. [OpenJDK](https://adoptopenjdk.net/releases.html?variant=openjdk14&jvmVariant=hotspot) - 14+

### IDE Setup

We use IntelliJ Ultimate as our IDE since it provides strong support for Spring Boot, Go, Kubernetes, and several other related technologies. When you join, you should already have a request submitted for IntelliJ Ultimate, but check with your manager if you don't get a license emailed to you within a few days. In the meantime, IntelliJ Ultimate can be "pre-installed" since it provides a trial license period.
Setup the Java coding style to be used by the IntelliJ editor when reformatting. First [download](https://raw.githubusercontent.com/google/styleguide/gh-pages/intellij-java-google-style.xml) Google's Java coding style configuration for IntelliJ. In IntelliJ's preferences, navigate to the section "Editor > Code Style > Java" and import the downloaded XML file.

## Setup Your Dev Environment

Check out and import the latest [Ceres](https://github.com/racker/ceres) branch into the Intellij IDE and add a new run-time configuration with the following details.

* _Main class: com.rackspace.ceres.app.CeresApplication_
* _profiles: downsample,ingest,query,dev_
* _Runtime JRE: 14+_

For more details refer [README](https://github.com/racker/ceres/blob/master/README.md). It should walk you through the necessary steps

Note: While running the unit tests if you face any exception related to testcontainer one needs to pull the docker image "testcontainers/ryuk:0.3.0" and re-run the test.

`$ docker pull testcontainers/ryuk:0.3.0`

### State of the Project

Ceres is a multi-tenant product that gives a platform for storing and serving time-series metrics generated by different monitoring systems. The service that we are building is CERES which provides a REST API for metrics ingestion and retrieval in the background, rollups are batch-processed offline so that queries for large time-periods are returned quickly. Data from ceres can be used to construct dashboards, generate reports, graphs or for any other use involving time-series data.

### Software Development Lifecycle

Ceres uses GCP Cloud Builds for CI/CD pipeline to build the application and deploy it on the GCP platform.

### Submitting a Pull Request to Ceres

When preparing for a pull request you will first create a branch in your local workspace and check that out. The branch naming convention is {username}/{short-description} replacing each placeholder appropriately. Feel free to commit as often as you want to the local branch since all commits get squashed during the final PR merge.

When your changes are ready, commit and push your new local branch to a new remote branch.

In GitHub, locate the appropriate repositories that were pushed and create a pull request making sure to address the following:
1. The title is brief but meaningful
1. The < >'s placeholders in the PR template have been replaced
1. Sections that totally don't apply can be designated as such with a "N/A"
1. Add all Ceres developers as reviewers. Feel free to leave off anyone that is out on PTO unless you would like someone specifically to be aware of the change when they get back.

After responding to changes and pushing new commits, be sure to re-request a review.

The repositories should already be set up to only use "squash and merge", but if any provide the choice, pick that one. After merging the PR it is recommended to use the "Delete branch" option that GitHub provides.
In your local workspace, you must checkout master and pull the latest, PR-merged changes into your local master branch using IntelliJ's "VCS > Update Project" action or git pull. It is also recommended that you delete the local branch to avoid confusion, but the tool provided here can be used to clean up local branches later.

## The Future

This section is to discuss what needs to happen in Ceres.

1. OpenTSDB API support for Grafana from the ceres application.
1. Dynamics down sampling partition assignments for balancing out data storage.

## References Links

For more detailed insights of the ceres application please refer to below links
1. [Ceres Design document](https://github.com/racker/ceres/blob/master/DESIGN.md)
1. [UMB Ceres Ingester Repo](https://github.com/Rackspace-Segment-Support/umb-ceres-ingestor)
1. [Ceres Docs Internal](https://github.com/Rackspace-Segment-Support/ceres-docs-internal)
1. [Accessing Load Test Cluster](https://github.com/Rackspace-Segment-Support/ceres-docs-internal/tree/master/guides/accessing-loadtest-gke-cluster)

## Useful Resources

1. [Spring Boot Webflux](https://docs.spring.io/spring-framework/docs/current/reference/html/web-reactive.html) 
1. [Spring Reactive + Cassandra](https://docs.spring.io/spring-data/cassandra/docs/current/reference/html/#reference)
1. [Spring Data Redis](https://docs.spring.io/spring-data/data-redis/docs/current/reference/html/#reference) 













