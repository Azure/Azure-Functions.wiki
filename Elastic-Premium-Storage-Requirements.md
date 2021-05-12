It's highly recommended to use Azure Files when running Elastic Premium or Consumption Azure Functions. In order to setup Azure Files, the following Application Settings are required:
- [WEBSITE_CONTENTAZUREFILECONNECTIONSTRING](https://docs.microsoft.com/en-us/azure/azure-functions/functions-app-settings#website_contentazurefileconnectionstring)
- [WEBSITE_CONTENTSHARE](https://docs.microsoft.com/en-us/azure/azure-functions/functions-app-settings#website_contentshare)

An Elastic Premium or a Consumption function app without an Azure Files content share may run into availability issues.