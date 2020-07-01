## Introduction
Mathpar Learning is a part of Mathpar system which represents the **distance education** and **monitoring** component. For more non-technical information please consider consulting the `General information` section of the wiki

## General information
Mathpar Learning was designed with cloud technologies in mind which resulted in adopting microservices architecture in backend, CI/CD approach and B/G deployment.

***
### Backend
Backend consist of the following services:
- Gateway ([repository](https://github.com/MathparLearningTeam/Gateway); Technologies: Java)
- Account ([repository](https://github.com/MathparLearningTeam/Account); Technologies: Java, MySQL)
- School ([repository](https://github.com/MathparLearningTeam/School); Technologies: Java, MySQL)
- Tasks ([repository](https://github.com/MathparLearningTeam/Tasks); Technologies: Java, MySQL)
- Plans ([repository](https://github.com/MathparLearningTeam/Plans); Technologies: Java, MySQL)
- Secrets Manager([repository](https://github.com/MathparLearningTeam/SecretManager); Technologies: Java)

CI/CD is implemented using Jenkins pipelines. They are available in the following [repository](https://github.com/MathparLearningTeam/School).

B/G approach is implemented via scripts but currently isn't fully automatic and due to the low demand is disabled. Scripts for deployment are still in use by Jenkins pipelines and are available in the following [repository](https://github.com/MathparLearningTeam/IaC)
***
### Frontend
Frontend is written in Vuejs and contains of single project available in the following [repository](https://github.com/MathparLearningTeam/Client). It is distributed using maven repository because all the assets are hosted by the Java service (Gateway service).
***
### QA
QA is automated as per CI/CD requirement. There are 2 tiers of automatic QA:
- Unit tests for each module
- Test framework written in Java(framework: Cucumer)
Unit tests are maintained by developers and are available in the appropriate folder in each module's repository. Api framework is developed as a separate service available in the following [repository](https://github.com/MathparLearningTeam/ApiTestFramework)