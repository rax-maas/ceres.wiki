# Ceres Onboarding

## Welcome to the Ceres onboarding page!

The main objective of this page is to onboard new devs onto the Ceres project. To become a productive Ceres dev, you're going to want to go through the following steps.

## Index
1. [Request Access To Development Resources](https://github.com/racker/ceres/wiki#request-access-to-development-resources)
2. [Request Access to Metrics Environments](https://github.com/racker/ceres/wiki#request-access-to-metrics-environments)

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

### Java Installation

You need to install JDK 14 in your system which can be downloaded easily from [AdoptOpenJDK](https://adoptopenjdk.net/releases.html?variant=openjdk14&jvmVariant=hotspot)

### IDE Setup

We use IntelliJ Ultimate as our IDE since it provides strong support for Spring Boot, Go, Kubernetes, and several other related technologies. When you join, you should already have a request submitted for IntelliJ Ultimate, but check with your manager if you don't get a license emailed to you within a few days. In the meantime, IntelliJ Ultimate can be "pre-installed" since it provides a trial license period.
Setup the Java coding style to be used by the IntelliJ editor when reformatting. First [download](https://raw.githubusercontent.com/google/styleguide/gh-pages/intellij-java-google-style.xml) Google's Java coding style configuration for IntelliJ. In IntelliJ's preferences, navigate to the section "Editor > Code Style > Java" and import the downloaded XML file as shown here:







