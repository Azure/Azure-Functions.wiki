In most scenarios, the unit of deployment should be the Function App, and not individual functions. Deploying a Function App is essentially identical to deploying a Web App, and can be done using the following techniques:

- **zipdeploy**: simple API that works from any client. See details [here](https://docs.microsoft.com/en-us/azure/app-service/app-service-deploy-zip).
- **msdeploy** (aka WebDeploy): this is what VS typically uses. The drawback is that it only works from Windows clients, so zipdeploy is generally preferred.
- **ARM template**: you can use the msdeploy ARM provider to do this. Sample [here](https://github.com/davidebbo/AzureWebsitesSamples/blob/master/ARMTemplates/FunctionsWebDeploy.json)
- **git**: you can deploy either by pushing directly to a git endpoint, or by connecting it to a GitHub (or other) repo.
- **VSTS CI/CD pipeline**: see [here](https://blogs.msdn.microsoft.com/visualstudioalmrangers/2017/10/04/azure-function-ci-cd-devops-pipeline/) for more info.

All of these techniques are about deploying the entire content of your Function App at once, which is what you should be doing.

While there is an [API](https://github.com/projectkudu/kudu/wiki/Functions-API) which supports deploying individual Functions in a limited way, its use is not recommended (the API exists mostly for interaction with Logic Apps).