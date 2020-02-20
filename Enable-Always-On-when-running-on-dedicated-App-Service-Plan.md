Azure Functions can run on either a [Consumption Plan](https://docs.microsoft.com/azure/azure-functions/functions-scale#consumption-plan), [Premium Plan](https://docs.microsoft.com/azure/azure-functions/functions-scale#premium-plan), or a [dedicated (App Service) Plan](https://docs.microsoft.com/en-us/azure/azure-functions/functions-scale#app-service-plan). If you run in a dedicated mode, you need to turn on the **Always On** setting for your Function App to run properly. The Function runtime will go idle after a few minutes of inactivity, so only HTTP triggers will actually "wake up" your functions. This is similar to how WebJobs must have **Always On** enabled.

When running in a Consumption Plan or Premium Plan you **should not** enable Always On. On a Consumption plan the platform activates function apps automatically and on a Premium plan the platform keeps your desired number of pre-warmed instances always on automatically.

For more information, see [Always On](https://docs.microsoft.com/en-us/azure/azure-functions/functions-scale#always-on) in the Azure Functions Documentation.

## Warning:

Enabling **Always On** on a [Premium Plan](https://docs.microsoft.com/azure/azure-functions/functions-scale#premium-plan) will cause unnecessary scale out of your plan and generate a number of 503 responses.