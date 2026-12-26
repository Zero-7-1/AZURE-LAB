# GOAL OF THIS LAB

🥅 Deploy a Web App using App Service of Azure

🥅 Paying attention to Service Plan Options, importing codes to App Service and things we don't have to do as compared to hostings in VM.

## Deploying a Web App using App Service

**Step 1:** Select the App Service from Azure Portal's homepage or search for it.
![Azure App Service](./Snaps/Screenshot%202026-12-26%20123458.png)

**Step 2:** Click on Create option inside App Service tab. We will see below showed option. Go with first option Web App for this lab.
![App Service Create Options](./Snaps/Screenshot%202026-12-26%20123612.png)

**Step 3:** Here like we created VM, need to feel details starting with Subscription and resource group. Our app name should be unique to Azure. We need to select a publich method - Code or Docker Container or Static Web Page. We go with first Code option for this lab. We need to select then a runtime stack as our code language. Operating System will be selected based on the stack but we do not have to manage it. After that Region is selected.
![App Service Filling Details](./Snaps/Screenshot%202026-12-26%20124344.png)
![App Service Filling Details](./Snaps/Screenshot%202026-12-26%20124218.png)

**Step 4 (Pricing Plans):** Pricing plan is separate Azure resource associated to App Service. Pricing plan have a name which is auto given or we can create new one. After this we select a plan which will affect how our app service will perform. We have free tier and a basic tier with other options. We select basic plan for this lab.
![Pricing Plan App Service](./Snaps/Screenshot%202026-12-26%20124823.png)
![Pricing Plan App Service](./Snaps/Screenshot%202026-12-26%20125054.png)

Zone Redundancy is not available for Free and Basic Tier.
![Redundancy Zone](./Snaps/Screenshot%202026-12-26%20125319.png)

**Step 5:** We will keep the deployment option as it is but we can configure here to CI/CD so that when we updte our code base it gets auto updated to App Service in Azure. In the networking tab we have option to turn on/off public IP for our lab we want it to access from internet so we keep as it is. We also have an application insights but not available in our basic plan. Finally review and create. After some time our App Service is ready but we have not imported our code base yet. We get a default domain to access the web page.

![Deployment App Service](./Snaps/Screenshot%202026-12-26%20125528.png)
![Deployment App Service](./Snaps/Screenshot%202026-12-26%20125801.png)
![Deployment App Service](./Snaps/Screenshot%202026-12-26%20125914.png)
![Deployment App Service](./Snaps/Screenshot%202026-12-26%20130012.png)
![Deployment App Service](./Snaps/Screenshot%202026-12-26%20130033.png)
![Deployment App Service](./Snaps/Screenshot%202026-12-26%20130043.png)
![Deployment App Service](./Snaps/Screenshot%202026-12-26%20130133.png)

## Importing Codebase to Azure App Service

**Step 1:** From the left side menu go to Deployment and click on Deployment Center
![Importing Code to App Service](./Snaps/Screenshot%202026-12-26%20130637.png)

**Step 2:** We now have to select import source. We will go with GitHub. After GitHub authentication select the Organisation as your account, target Reposistory and Branch. A workflow will be auto created by Azure. Save the changes. After this point App Service pulls the code from the source. Now click the domain link our web page is live.
![Importing Code to App Service](./Snaps/Screenshot%202026-12-26%20130729.png)
![Importing Code to App Service](./Snaps/Screenshot%202026-12-26%20131217.png)
![Importing Code to App Service](./Snaps/Screenshot%202026-12-26%20131239.png)

## END OF THE LAB 👨🏻‍💻⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️⚠️
