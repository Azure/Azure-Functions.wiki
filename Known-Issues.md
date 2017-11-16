Known issues across Azure Functions projects.

## Azure Functions on Linux Preview
* Running Azure Functions on Linux from the Azure Portal causes double invocation: https://github.com/Azure/Azure-Functions/issues/568.
* [Custom deployment scripts](https://github.com/projectkudu/kudu/wiki/Custom-Deployment-Script) needed to enable source control deployment for Azure Functions on Linux such as the [sample captured in the documentation](https://docs.microsoft.com/azure/azure-functions/functions-create-first-azure-function-azure-cli-linux).