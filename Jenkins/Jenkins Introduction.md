Jenkins/
│
├── Jenkins Introduction.md
└── Jenkins Administration & CI-CD.md

Instead of creating 10+ Jenkins files, let's first complete the core concepts.

Jenkins Introduction

What is Jenkins?
Jenkins is an open-source automation server used to automate software build, test, and deployment processes.
Jenkins is one of the most popular Continuous Integration and Continuous Delivery (CI/CD) tools.

Why Jenkins?
Before Jenkins:

Developer
   ↓
Manual Build
   ↓
Manual Testing
   ↓
Manual Deployment

After Jenkins:
Developer
   ↓
GitHub
   ↓
Jenkins
   ↓
Build
   ↓
Test
   ↓
Deploy

Everything becomes automated.

What is CI/CD?
Continuous Integration (CI)
Developers frequently push code changes to GitHub, and Jenkins automatically builds and tests the application.

Continuous Delivery (CD)
Jenkins prepares the application for deployment automatically.

Continuous Deployment
Jenkins automatically deploys the application to production after successful testing.

Jenkins Architecture
GitHub
   ↓
Jenkins
   ↓
Build Tool (Maven)
   ↓
Artifact (WAR/JAR)
   ↓
Tomcat/Nexus/Docker/Kubernetes

Installing Jenkins
Install Java
yum install java-21-amazon-corretto -y

Add Jenkins Repository
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/rpm-stable/jenkins.repo

Install Jenkins
yum install jenkins -y

Start Jenkins
systemctl start jenkins

Enable Jenkins
systemctl enable jenkins

Check Status
systemctl status jenkins

Jenkins Default Port
8080

Access Jenkins:
http://<public-ip>:8080

Make sure port 8080 is open in the Security Group.

Jenkins Home Directory
/var/lib/jenkins

This path stores:
Jobs
Plugins
Workspaces
Configurations
Build History
Plugins

Plugins are used to integrate Jenkins with different tools.

Common Plugins:
Git Plugin
Maven Plugin
SonarQube Plugin
Docker Plugin
Kubernetes Plugin
Nexus Plugin

What are Webhooks?
A webhook allows GitHub to automatically notify Jenkins when code changes are pushed.

Flow:
Developer
   ↓
GitHub Push
   ↓
Webhook
   ↓
Jenkins Trigger
   ↓
Build Starts

Multibranch Pipeline
Multibranch Pipeline automatically discovers and builds all branches available in a GitHub repository.
Useful when multiple developers work on different branches.

Build Failure Troubleshooting

If a build fails:
Open Jenkins Job
Click Build Number
Click Console Output
Read error logs

Console Output is the first place to investigate failures.

Real-Time Example
A developer pushes code to GitHub.

GitHub
   ↓
Webhook
   ↓
Jenkins
   ↓
Maven Build
   ↓
WAR File
   ↓
Tomcat Deployment

Application is deployed automatically without manual intervention.
---------------------------------------------------------------
Important Interview Questions

What is Jenkins?
Jenkins is an open-source automation server used for CI/CD automation.

Why do we use Jenkins?
To automate build, test, and deployment processes.

What is the default Jenkins port?
8080

What is Jenkins Home Directory?
/var/lib/jenkins

What is a Webhook?
A webhook automatically triggers Jenkins jobs whenever code changes are pushed to GitHub.

Where do you check build failures?
Console Output
Next file:
Jenkins Administration & CI-CD.md

will contain:
Maven Integration
Tomcat Integration
Nexus Integration
Master & Slave (Agent Nodes)
Backup & Restore
Build Executors
Pipelines
SonarQube
Parameters
Post Build Actions
Throttle Builds
