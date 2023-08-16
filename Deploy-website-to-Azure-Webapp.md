1. Build the project using below command
 npm run build

2. Login to Azure from VS code using Azure Sign-in command
3. Go to required subscription
4. Create an App Service plan if not already created
5. Create a WebApp and use the build folder that got created when you ran step 1
Make sure SCM DO BUILD DURING DEPLOYMENT option is set to false
<img width="740" alt="image" src="https://github.com/coldbreeze77/React/assets/62038305/bfe53004-a4eb-478a-bf4e-c3d50d001033">


If you want to stop/kill web deployment run below command in Azure CLI
az webapp deployment source delete --name Al-Maqam-Al-Ali-webapp --resource-group Al-Maqam-Al-Ali_Resource_Group