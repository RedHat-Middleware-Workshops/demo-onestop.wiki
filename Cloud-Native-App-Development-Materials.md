# Demo Resources

| Resource Name | Use Case(s) | Technical Usage |
| --------------| ----------- | --------------- |
| Red Hat Microsweeper Demo with Quarkus on Red Hat OpenShift Service on AWS (ROSA) ([Repo](https://github.com/redhat-mw-demos/microsweeper-quarkus/tree/ROSA)) | Test a Quarkus App with Local DynamoDB, Deploy the Quarkus App to Red Hat OpenShift Service on AWS, Integrate with Amazon Simple Email Service | Quarkus, ROSA, AWS DynamoDB, AWS SES |
| Red Hat Microsweeper Demo with Quarkus on Azure Red Hat OpenShift (ARO) ([Repo](https://github.com/redhat-mw-demos/microsweeper-quarkus/tree/ARO)) | Test a Quarkus App Locally with PostgreSQL Dev Service, Deploy the Quarkus App to Azure Red Hat OpenShift (ARO), Evolve Serverless Functions with Quarkus on Azure Red Hat OpenShift | Quarkus, ARO, Azure Database for PostgreSQL, OpenShift Serverless |
| Enter Serverless Functions with Quarkus ([Repo](https://github.com/RedHat-Middleware-Workshops/enter-serverless-functions)) | Showcase how quickly developers can create cloud-native microservice projects using Quarkus. Then, the application can be deployed to a function to AWS Lambda and OpenShift Serverless with JVM and Native mode | Quarkus, AWS Lambda, AWS HTTP API, AWS IAM Role, AWS S3, OpenShift Serverless Function, Kn func |
| Quarkus on Azure ([Repo](https://github.com/jamesfalkner/microsweeper-appservice), [Video](https://github.com/jamesfalkner/microsweeper-appservice)) | Manage Quarkus applications on public cloud | Quarkus, Azure App Service |
| Deploy Todo apps using EAP Helm Charts([Video](https://youtu.be/Ms-v2x6OyF0)) | Simplify app deployment to OpenShift using JBoss EAP and Helm 3 | JBoss EAP 7.4, JBoss EAP XP 3.0, OpenShift 4.8 |
| Continuous Testing in Quarkus ([Video](https://youtu.be/0JiE-bRt-GU)) | Demonstration of the new Continuous Testing feature released in Quarkus 2 | Quarkus |
| Developing Reactive Streams with Quarkus and Red Hat OpenShift Streams for Apache Kafka ([Repo](https://github.com/redhat-mw-demos/quarkus-rhosak-demo), [Video](https://youtu.be/WDPx7abR328)) | Showcase how to develop reactive streams with Quarkus as well as connecting a Kafka instance on Quarkus and Red Hat OpenShift Streams(RHOSAK) | Quarkus, Managed Kafka |
| Learning Quarkus faster with Quickstarts on Developer Sandbox([Video](https://youtu.be/QWsq3Mgi_-4)) | Introduce new quick starts on Developer Sandbox how to get started with Quarkus apps development by S2I and Helm | Quarkus, Quick Starts, Developer Sandbox, CodeReady Workspaces, OpenShift |
| Zero Config Setup with Quarkus DevServices([Repo](https://github.com/redhat-mw-demos/quarkus-devservices), [Video](https://youtu.be/yiFjAru09l8)) | When starting an application in dev mode, Quarkus is now able to automatically start database containers. Quarkus will automatically pick a database container image for you based on the database extensions selected in the project. | Quarkus |
| [Emergency Response Demo](erdemo.io) | [First Responder demo, with multiple use cases across our portfolio](http://www.erdemo.io/about) | OpenShift, Quarkus, Vert.x, Spring Boot, Node.js, Data Grid, Decision Manager, Process Automation Manager, AMQ Streams, Debezium, Single Sign-On, Ansible, Jenkins |
| OCP4 Quarkus Debezium AMQ Streams Demo ([Guide](https://docs.google.com/document/d/1XoExfNyF7LxYkM_BbIzflr6iZF66h7QgJyrTKHpoECY/edit), [Repo](https://github.com/snandakumar87/demo-guide-instructions/blob/main/Cloud%20Native%20Development%20-%20Demo%20Guide.docx), [Video](https://www.youtube.com/watch?v=90hRxJ3siMw)) | The customer has a legacy Java EE application, in this case, WebSphere, that they need to modernize to microservices that are running on OpenShift. The original code is old and unmaintainable, and a traditional “decompose the monolith” strategy is untenable. Additionally, as a mission-critical application, it needs to remain operational and maintain reliability and performance during this period of modernization. Demonstrates how to modernize a legacy stock trader application (DayTrader) to event-driven microservices using the Transactional Outbox pattern, which is a prescriptive way to implement change data capture (CDC) | OpenShift, CodeReady Workspaces, OpenLiberty (ex-WebSphere), Quarkus, AMQ Streams, Debezium, MySQL, PostgreSQL |
| Deploy Quarkus everywhere with Red Hat Enterprise Linux ([Repo](https://github.com/sshaaf/quarkus-edge-mqtt-demo), [Blog](https://developers.redhat.com/blog/2021/04/07/deploy-quarkus-everywhere-with-red-hat-enterprise-linux-rhel#what_is_the_red_hat_build_of_quarkus_)) | Quarkus and RHEL at the network edge | Quarkus, RHEL, MQTT |
| Spring Boot on Quarkus: Magic or Madness? ([Repo](https://github.com/edeandrea/todo-spring-quarkus), [Blog](https://developers.redhat.com/blog/2021/02/09/spring-boot-on-quarkus-magic-or-madness)) | Spring Boot -> Quarkus | Quarkus, Spring Boot |
| Build the bootable JAR with JBoss EAP XP 2.0 ([Repo](https://github.com/redhat-mw-demos/xp20-demo), [Video](https://youtu.be/jNHu5tyjJpE)) | Application Migration & Modernization | JBoss EAP 7.3, MicroProfile XP 2.0 |
| Red Hat Build of Quarkus 1.7 with OpenShift Serverless ([Repo](https://github.com/redhat-mw-demos/rhbq17-native), [Video](https://youtu.be/WS99MyypDzM)) | Serverless with RHBQ	| Red Hat Build of Quarkus, OpenShift Serverless |
| Red Hat Data Grid and Quarkus Serverless ([Repo](https://github.com/redhat-mw-demos/quarkus-dg-tls), [Video](https://youtu.be/vT63u73zO3o)) | Serverless with Distributed Caches | Red Hat Data Grid, Red Hat Build of Quarkus, OpenShift Serverless |
| Quarkus Funqy OpenShift Serverless ([Repo](https://github.com/redhat-mw-demos/quarkus-funqy-serverless), [Video](https://youtu.be/fQFVwoXWRto)) | Serverless | Quarkus, Funqy, OpenShift Serverless |
| Quarkus Funqy Amazon Lambda ([Repo](https://github.com/redhat-mw-demos/quarkus-funqy-serverless), [Video](https://youtu.be/BFG2LZIhzOw)) | Serverless with AWS | Quarkus, Funqy, Amazon Lambda |
| TODO Application with Quarkus ([Repo](https://github.com/redhat-mw-demos/todo-demo-app)) | CRUD data transaction | Red Hat Build of Quarkus, H2, PostgreSQL, Micrometer, Dev UI, CodeReady Workspaces |
| Coffeeshop Demo with Quarkus ([Repo](https://github.com/redhat-mw-demos/quarkus-coffeeshop-demo)) | Reactive services | Quarkus, Kafka, Reactive |
| Quarkus Brings Serverless to Java Developer ([Repo](https://github.com/redhat-mw-demos/quarkus-knative-demo), [Video](https://youtu.be/t4BYctMfNCs)) | Serverless | Red Hat Build of Quarkus, OpenShift Serverless |
| Deploying Multiple Cloud-Native Apps with OpenShift Serverless ([Repo](https://github.com/redhat-mw-demos/serverless-runtimes-demo), [Video](https://youtu.be/teHtuV9edvU))	| Cloud-native runtimes for Serverless | Red Hat Build of Quarkus, Spring Boot, Node.js, Go, Python, OpenShift Serverless |
| Red Hat JBoss EAP 7.3 Kubernetes Operator Demo ([Video](https://youtu.be/QGPmeLIUq4Y)) | Day 1 & 2 operation automation | JBoss EAP, Operator, OpenShift |
| Red Hat JBoss EAP 7.3 S2I Custom CLI Scripts Demo ([Video](https://drive.google.com/file/d/1gyEH83AfHV54QxauuJZTjxtvzAubHPGl/view?usp=sharing)) | App server management | JBoss EAP, OpenShift, Custom Script |
| Red Hat JBoss EAP 7.3 Packaging Features Demo ([Video](https://youtu.be/aIwHhQ02FnA)) | Content Trimming | JBoss EAP, OpenShift, Packaging EAP |
| Observability & Monitoring with MicroProfile and EAP 7.3 ([Video](https://youtu.be/u_-ylSiFGdw)) | Observability & Monitoring | JBoss EAP XP, MicroProfile, Prometheus, Grafana, Jaeger |
| Change Data Capture with Debezium ([Repo](https://github.com/jbossdemocentral/debezium-demo), [Video](https://www.youtube.com/watch?v=LVizd46AD_Q))	| Capture database changes to enable a data pipeline for data replication | Red Hat Integration, Debezium, Camel Kafka Connectors, Service Registry |
| 3scale & Service Mesh ([Repo](https://github.com/satyaj/servicemesh-3scale-demo)) | This demo includes a sample Microservices application (BookInfo), and the setting up of Service Mesh and API Management configurations in order to show the Integration | OpenShift Service Mesh, Red Hat 3scale API Management, Red Hat Single Sign-On, Kiali, Jaeger |
| Serverless Eventing - Covid-19 outbreak demo  ([Repo](https://github.com/weimeilin79/coronavirus), [Video](https://videos.learning.redhat.com/media/1_57izbxg0)) | Serverless, Integration, Eventing Camel K, Apache Kafka |
| 3Scale API Security with OpenID Connect ([Repo](https://github.com/jbossdemocentral/3scale-security-oidc-demo), [Video](https://vimeo.com/259970326)) | Using RH SSO to enable OpenID Connect and protect public APIs without changing the backend services | 3scale API Management, Red Hat SSO, Fuse, AMQ Broker, Node.js |
| AMQ Examples ([Repo](https://github.com/hguerrero/amq-examples)) | Connecting clients to AMQ Broker or AMQ Streams (Kafka) using Apache Camel, Spring, NodeJS, and Quarkus | Kafka, AMQ Broker, AMQ clients, Fuse, Service Registry, Quarkus, Kafka Streams |
| Contract First Application Development with Events ([Repo](https://github.com/weimeilin79/avroprotobuf), [Video](https://www.youtube.com/watch?v=vm8gm0z0ORk&t=2s), [Blog](https://dzone.com/articles/contract-first-development-the-event-driven-way))	| Avro, protobuf schema definition, Camel	| Red Hat Integration (Camel, Camel Quarkus, and Apache Kafka), Service Registry |
| RHDM 7 Quick Loan Bank ([Guides](https://github.com/jbossdemocentral/rhdm7-qlb-loan-demo)) |  See how the loan calculations and approvals can be automated through these assets and how we can do unit testing of these rules through Test Scenarios.  Use Decision Central to author and deploy the rules, into the Decision Engine, and we'll use a custom front-end application to consume the rules deployed in the Decision Engine | Red Hat Decision Manager 7, Node.js front-end application UI, OpenShift |
| Order Management Demo ([Guide](https://github.com/jbossdemocentral/rhpam7-order-management-demo-repo)) | Use business process, decisions, test scenarios, and business dashboards to show the power of business process automation with PAM. Also contains a subprocess with process compensation concepts.	| Red Hat Process Automation Manager 7 |

***

# Hands-on Lab Instructions - _Text Only_

**_NOTE:_** This is only lab guides so if you need to provision the workshop environment, please contact to Red Hat Sales team.

### Containers and Cloud-Native Roadshow Dev Track

![ccn-goal](https://github.com/redhat-mw-demos/demo-onestop/blob/main/images/ccn-goal.png)

* [Optimizing Existing Applications](http://bit.ly/ccn-dev-m1)
* [Debugging, Monitoring, and Continuous Delivery](http://bit.ly/ccn-dev-m2)
* [Control Cloud-Native Apps with Service Mesh](http://bit.ly/ccn-dev-m3)
* [Advanced Cloud Native with Event-Driven Serverless](http://bit.ly/ccn-dev-m4)

### Quarkus Hands-on Workshop

![quarkus-goal](https://github.com/redhat-mw-demos/demo-onestop/blob/main/images/spring2quarkus-data-diagram.png)

* [Basic Quarkus Lab](https://bit.ly/quarkus-workshop-m1)
* [Advanced Quarkus Lab](https://bit.ly/quarkus-workshop-m2)
* [Spring Boot to Quarkus Lab](https://bit.ly/quarkus-workshop-m3)

### Spring to Quarkus tutorial

* [Hands-on tutorial](https://github.com/RedHat-Middleware-Workshops/spring-to-quarkus-todo) based on a demo application that [builds and runs as either Spring Boot or Quarkus](https://developers.redhat.com/blog/2021/02/09/spring-boot-on-quarkus-magic-or-madness)
* This tutorial takes a Spring Boot application using Spring MVC, Spring Data JPA, and a PostgreSQL database and converts it to Quarkus with little-to-no source code changes. It uses the [Migration Toolkit for Applications](https://developers.redhat.com/products/mta/overview) to analyze the Spring Boot application and offer suggestions for how to migrate it to Quarkus

### DataGrid Workshop

![datagrid](https://github.com/redhat-mw-demos/demo-onestop/blob/main/images/dg_edit_CR.png)

* [Red Hat Data Grid - From zero to hero](https://bit.ly/dg-workshop-guides)

### Red Hat PAM and DM Workshop
* [Intro: PAM Components and Architecture Overview and Business Use Case](https://red.ht/rhpam-workshop-module1-guides)
* [Business Rules and Decisions](https://red.ht/rhpam-workshop-module2-guides)
* [Processes and Case Management](https://red.ht/rhpam-workshop-module3-guides)
* [Business Dashboards](https://red.ht/rhpam-workshop-module4-guides)

### RHPAM/RHDM step-by-step guides

* [Getting started with Decision and Kogito](https://red.ht/getting-started-decisions-kogito)
* [Getting Started with DMN](https://red.ht/getting-started-dmn-rhdm-v7)
* [Event-driven processes on RHPAM](https://red.ht/kafka-workshop-rhpam)
* [Getting started with RHPAM Operator](https://red.ht/operator-workshop-rhpam)
* [RHPAM: Using VSCode to work on your KIE Server-based projects](https://red.ht/authoring-vscode-kieserver-guides)
* [Red Hat PAM + Fuse: automating processes, decisions and rest calls with Process Automation Manager](https://red.ht/pam-fuse-loan-approval-workshop)

### EAP on Azure App Service workshop

* Learn how to migrate an on-premises Jakarta EE application to JBoss EAP using the Migration Toolkit for Applications, then set up GitHub Action workflows to deploy your app to staging environments, and secure your app using the App Service Environment.
* [Lab Instructions](https://github.com/Azure-Samples/workshop-migrate-jboss-on-app-service)
* [Start here!](https://azure-samples.github.io/workshop-migrate-jboss-on-app-service)