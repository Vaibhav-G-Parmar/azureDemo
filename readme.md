# Azure Spring Boot Demo

A lightweight Spring Boot 3 application fully automated and deployed to **Azure App Service** via **GitHub Actions CI/CD**.

## CI/CD Pipeline Status
*Automated build and deployment process.*

![img_1.png](img_1.png)

## Live Deployment
*The application successfully running on Azure.*

![img_2.png](img_2.png)

## Tech Stack
* **Language:** Java 21
* **Framework:** Spring Boot 3
* **Platform:** Azure App Service (Linux)
* **CI/CD:** GitHub Actions

## Challenges Faced & Resolved
* **Azure Quota Restrictions:** Encountered "Operation cannot be completed without additional quota" while provisioning Free-tier Linux VMs. *Resolved by re-provisioning in a different region (Central US) with higher capacity.*
* **Authentication Security Defaults:** Azure's default security settings blocked the download of the Publish Profile. *Resolved by enabling "SCM Basic Auth Publishing Credentials" in App Service configuration.*
