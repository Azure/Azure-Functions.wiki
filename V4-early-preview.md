# Quickstarts: Azure Functions V4 (.NET 6.0) early preview

To try out the Azure Functions .NET 6.0 early preview, you need to use Azure Functions Core Tools V4 preview to create, run, and deploy your project. You can use Visual Studio or Visual Studio Code to edit your project.

For more details about this early preview and limitations, see our [announcement blog post](https://aka.ms/functions-dotnet6earlypreview).

## Install Azure Functions Core Tools V4 preview

Azure Functions Core Tools currently does not support side-by-side installation of multiple versions. To test out the Azure Functions early preview for .NET 6.0, you must uninstall previous versions of Core Tools before installing Core Tools V4 preview using npm.

1. Uninstall previous versions of Azure Functions Core Tools. How you uninstall it depends on how you acquired it. To check for existing versions:
    ```bash
    # bash
    which func
    
    # powershell
    Get-Command func
    ```

1. If you do not have npm, install Node.js 12 or 14.

1. Install Core Tools V4 preview from npm.
    ```bash
    npm i -g azure-functions-core-tools@4 --unsafe-perm true
    ```

1. Confirm that it is correctly installed and the version is 4.x.
    ```bash
    func --version
    ```

## Getting started with .NET 6.0

### .NET 6.0 in-process

You can run .NET 6.0 in-process in Azure Functions V4 preview. The in-process programming model supports all Azure Functions features, including Durable Functions and rich SDK bindings.

1. In a new folder, initialize a project.
    ```bash
    func init --csharp
    ```

1. Open the _.csproj_ project file and ensure that the target framework is `net6.0`.
    ```xml
    <TargetFramework>net6.0</TargetFramework>
    ```

1. Create an HTTP function.
    ```bash
    func new --name HttpExample --template "HTTP trigger" --authlevel "anonymous"
    ```

1. Run the function app locally. The function should be accessible at `http://localhost:7071/api/HttpExample`.
    ```bash
    func start
    ```

1. Create a .NET function app in Azure in the Portal or follow [these instructions](https://docs.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-csharp#create-supporting-azure-resources-for-your-function). For now, you will create a .**NET Core 3.1** app on **Windows**. Core Tools will update the app to the correct host and language versions.

1. Deploy the app to Azure.
    ```bash
    func azure functionapp publish $FUNCTION_APP_NAME --force
    ```

Check the deployment output for the URL to test your app.

### .NET 6.0 isolated

.NET isolated is a new programming model introduced for .NET functions. It currently supports .NET 5 in production. It also works with .NET 6 and Azure Functions V4 preview.

> Note: Currently you need both the .NET Core 3.1 and .NET 6.0 SDKs installed to build isolated function apps. You only need .NET 6.0 to run the apps.

1. In a new folder, initialize a project.
    ```bash
    func init --worker-runtime dotnet-isolated
    ```

1. Currently, a .NET 5 project is created. Open the _.csproj_ project file and change the target framework to `net6.0`.
    ```xml
    <TargetFramework>net6.0</TargetFramework>
    ```

1. Create an HTTP function.
    ```bash
    func new --name HttpExample --template "HTTP trigger" --authlevel "anonymous"
    ```

1. Run the function app locally. The function should be accessible at `http://localhost:7071/api/HttpExample`.
    ```bash
    func start
    ```

1. Create a .NET function app in Azure in the Portal or follow [these instructions](https://docs.microsoft.com/en-us/azure/azure-functions/create-first-function-cli-csharp#create-supporting-azure-resources-for-your-function). For now, you will create a .**NET Core 3.1** app on **Windows**. Core Tools will update the app to the correct host.

1. Update the app from _dotnet_ to _dotnet-isolated_.
    ```bash
    az functionapp config appsettings set --settings "FUNCTIONS_WORKER_RUNTIME=dotnet-isolated" --name $FUNCTION_APP_NAME --resource-group $GROUP_NAME
    ```

1. Deploy the app to Azure. Note that the initial deployment needs to update settings and may take a while.
    ```bash
    func azure functionapp publish 20210608-dotnet-isolated --dotnet-version 6.0
    ```

Check the deployment output for the URL to test your app.