# Dapr

In AskVantage, we are using Dapr as a layer of abstraction between a state store service in code, and a concrete state store implementation.

## Using Dapr in code

In this chapter you will learn the basics about the Dapr State Store, and how to use it in code.

### Dapr Client

To understand how Dapr state storage works, we need to inspect a few files.
- Open the file `src/AskVantage/Apis/ImageApi/Services/DaprTextStateService.cs`. This file contains a service that operates on the `DaprClient`. This client uses GRPC to talk to the Dapr sidecar. 
Whenever we want to fetch, delete or store some state as a key/value pair, we can use the `DaprClient` for that. 

- Inspect the code to understand some of its operations:
  - Fetch: `public async Task<IEnumerable<TextState>> GetAllTexts(CancellationToken cancellationToken)`
  - Delete: `public async Task DeleteSingleText(string key, CancellationToken cancellationToken)`
  - Save: `public async Task SaveText(TextState text, CancellationToken cancellationToken)`

### Dapr Components

- The next step is to have a look at this line on top of the class definition:
  - `private const string StateStoreName = "imageapistatestorecomponent";` 
  - This indicates to the Dapr sidecar which configuration file (component) should be used. The component specifies the type of state store, and how to access it.
  - This file is part of the repository, you can find it here: `src/AskVantage/Aspire/AskVantage.AppHost/DaprComponents/statestore.yaml`
    The contents should look like this:
    ```yaml
    apiVersion: dapr.io/v1alpha1
    kind: Component
    metadata:
      name: imageapistatestorecomponent
      namespace: default
      labels:
        app: imageapistatestorecomponent
    spec:
      type: state.redis
      version: v1
      metadata:
      - name: redisHost
        value: localhost:6380
    ```
- Inspect the component file. It contains the name `imageapistatestorecomponent` that was also defined in code, which creates the link between code and configuration.
  - The `type` specifies that this is a component that describes a state store, and that the Dapr sidecar can expect it to be a Redis key/value API. 
  - Finally it specifies where to find it (localhost:6380) and it can provide credentials for the connection, optionally using secrets.
  - In the Service code, there's no reference to Redis at all, and we can replace the concrete state store implementation with a different one if needed (for example, when running in a different environment).


### Redis state store implementation
So far we've seen configuration, but what we don't know yet, it how the Redis state store got there. In the project, this is done by the Aspire AppHost.

- Open the file `src/AskVantage/Aspire/AskVantage.AppHost/Program.cs` and examine the code. The following code block starts up a containerized version of Redis:
  ```cs  
        var redisPassword =
            builder.AddParameter("Redis-Password", secret: true, valueGetter: () => "S3cr3tPassw0rd!");
       
        var redis = builder
            .AddRedis("redis", password: redisPassword)
            .WithHostPort(6380)     
            .WithLifetime(ContainerLifetime.Persistent)
            .WithRedisInsight();

  ```
  The first statement creates an Aspire parameter resource named `redisPassword` and gives it a value. This is a container that will only run inside your CodeSpace, so using proper secrets management is optional. If you don't want to check in any secrets, you can read this value from configuration and use the 'user secrets' functionality of .NET. In this lab, we chose to keep it as simple as possible.

  The second statement creates two Aspire container resources, the first is Redis itself, and the second is 'Redis Insight' which is a management tool for Redis. This is very useful to see what is going on within your Redis store during debugging. 
  > Note that port number `6380`, which is the same port that is specified in the Dapr component you saw earlier. Also note that the passwords match.

### Using a different Redis container
Of course, you don't have to use .NET Aspire to run Redis, you can also bring your own. To do this, you need to run the same container that Aspire ran for you earlier.

#### Modify the AppHost

- In the file `src/AskVantage/Aspire/AskVantage.AppHost/Program.cs` remove both the `redisPassword` and `redis` resources from the file, by removing the entire statements.
  ```cs  
        //Remove all this code:
        var redisPassword =
            builder.AddParameter("Redis-Password", secret: true, valueGetter: () => "S3cr3tPassw0rd!");
       
        var redis = builder
            .AddRedis("redis", password: redisPassword)
            .WithHostPort(6380)     
            .WithLifetime(ContainerLifetime.Persistent)
            .WithRedisInsight();

  ```
- On the `imageApiStateStore` resource, remove the code `.WaitFor(redis)` so the statement looks like this:
  ```cs
        string daprComponentsPath = Path.GetFullPath(Path.Combine(Path.GetDirectoryName(System.Reflection.Assembly.GetExecutingAssembly().Location)!, "..", "..", "..", "DaprComponents"));
        var imageApiStateStore = builder.AddDaprStateStore("imageapistatestorecomponent", new DaprComponentOptions
        {
            LocalPath = $"{daprComponentsPath}/statestore.yaml"
        });
  ```
- On the `imageApi` resource, remove the code `.WaitFor(redis)` again. Make sure to leave the `;` semicolon.

#### Running a Redis container

- The next step is to run a Redis container. Run the following command to run Redis, at the same port, with the same password:
  ```bash
  docker run -d --name redis -p 6380:6379 -e REDIS_PASSWORD="S3cr3tPassw0rd!" redis:8.2 redis-server --requirepass "S3cr3tPassw0rd!"
  ```
- Check if the container is running properly:
  ```bash
  docker logs redis
  ```  
- The last log line should look similar to this: `* Ready to accept connections tcp`
- The next step is to run the AppHost by going to the `Run and debug` menu item and clicking on the play button on top.
  <img width="516" height="228" alt="image" src="https://github.com/user-attachments/assets/c15bfece-2cef-42a0-b588-c0200649f266" />
- Use the 'Ports' tab to select the port of the Aspire Dashboard running at `18888` to ensure that all services except Redis have been launched by Aspire properly. It should look like this:

  <img width="555" height="577" alt="image" src="https://github.com/user-attachments/assets/bd809303-a8d9-4dd8-92af-6378a263859b" />

#### Aspire Dashboard
- Click on the Dapr Sidecar and then click `View Console Logs` on the top right corner of the screen.
  - Inspect the output logging
  - There should be a line like this: `level=info msg="Component loaded: imageapistatestorecomponent (state.redis/v1)" app_id=imageapi` 
  - This indicates that your sidecar was able to connect to Redis successfully.
- Return to your CodeSpace.
- In the 'Ports' tab, open the Frontend by clicking on the 'globe' icon next to the Port labeled `AskVantageFrontend-http (5223)`
- In your browser, open the development tools by pressing F12, or selecting it from the menu. (E.g. 'View' -> 'Developer' -> 'Developer Tools' within Edge)
- In the developer tools, click on the 'network' icon.
  <img width="1358" height="441" alt="image" src="https://github.com/user-attachments/assets/0ec0cdb6-d698-43d4-883d-caeb8d6f2e7b" />
- Next, in the Frontend app, click on the 'Questions' button, to fetch all saved questions. This screen will fetch saved questions from the Image API and display them. We expect this call to work and to return an empty collection. (As we have just replaced our state store with a brand new empty one.)
  - Examine the network call in the browser Development Tools, click on the top network call. It should look similar to this:

    <img width="696" height="335" alt="image" src="https://github.com/user-attachments/assets/74234bf3-3758-47ca-9d9e-5aacd4aef8aa" />

## Moving to Azure
- You have now successfully replaced the state store used by the Dapr sidecar, by replacing one Redis container with another. But there's more you can do. You can also use a more persistent state store, like an Azure Storage container.
- First, undo the changes you made earlier, so we have a clean working baseline:
  ```bash
  git reset --hard HEAD
  docker rm -f redis
  killall dotnet
  ```
### Log in with the Azure CLI
Your CodeSpace is preconfigured with the Azure CLI. Before we can create Azure resources, we need to be authenticated with Azure through Entra ID. 
We assume you have access to an existing Azure subscription. If you don't have one, sign up for a trial subscription [here]()
- Run the following command to log into your personal Azure subscription:
  ```bash
  az login --use-device-code
  ```
- Copy the device code, and use the instructions to sign in.
- If needed, select the proper subscription to work with.
- In Azure, all resources are grouped into Resource Groups. Every app deployment starts with the creation of one. There are a few ways to do this, one of the most reliable ways is by using a Bicep template. Open the file `infrastructure/resourcegroup.bicep` in VS Code. Examine the contents:

  ```bicep
  targetScope = 'subscription'
  param location string = 'westeurope'
  param name string = 'rg-workshop'

  resource resourceGroup 'Microsoft.Resources/resourceGroups@2021-04-01' = {
    name: name
    location: location
  }
  ``` 
- The word `targetScope` indicates that we want to deploy this template directly to your subscription. There's no resource group yet, that's what we are doing now. This deployment needs to happen at the subscription level. There are parameters with default values, that specify the Azure region to deploy to, and the name of the resource group. Finally, there's a resource definition that describes the Storage Account we want. It uses the parameters. A Resource Group is a very simple resource, so the amount of variables defined is limited.

### Create a Resource Group

Run the following command to use the Azure CLI to deploy the resource group, optionally change the `location`'s from `westeurope` to an Azure region close to you, like `eastus`:

  ```bash
  cd /workspaces/Workshop-Azure-AI/infrastructure
  az deployment sub create --location westeurope --name tempstorageaccountdeployment --template-file resourcegroup.bicep --parameters location=westeurope
  ```

### Create a Storage Account

- Once this has completed, it's time to create an Azure Storage Account. We will use this to store key/value pairs. (using the Blob storage feature of that Storage Account). Examine the contents of the next Bicep template `infrastructure/separateStorageAccount.bicep`:

  ```bicep
  param location string = resourceGroup().location
  param storageName string = 'sttemp${uniqueString(subscription().id)}'

  resource storage 'Microsoft.Storage/storageAccounts@2023-01-01' = {
    name: storageName
    location: location
    sku: {
      name: 'Standard_LRS'
    }
    kind: 'StorageV2'
    properties: {
      accessTier: 'Hot'
      allowBlobPublicAccess: false
      minimumTlsVersion: 'TLS1_2'
      publicNetworkAccess: 'Enabled'
    }
  }

  resource blobServices 'Microsoft.Storage/storageAccounts/blobServices@2023-01-01' = {
    name: 'default'
    parent: storage
  }

  resource daprStateContainer 'Microsoft.Storage/storageAccounts/blobServices/containers@2023-01-01' = {
    name: 'dapr-state'
    parent: blobServices
    properties: {
      publicAccess: 'None'
    }
  }

  output storageAccountName string = storage.name
  ```
- This file does not have the `targetScope`, which means it will be deployed at the 'resource group' scope. The specific resource group being the one we have just created of course. We will pass that as a command line argument later. The parameters of this template define the location of the resource, which can be different from the location of the resource group, but is usually not. The second parameter is the name of the storage account. This needs to be globally unique, so we use a random string generated on your personal Azure subscription's identifier. This ensures that all participants are able to deploy this template without modification. The bottom part of the bicep file describes the Storage Account resource. It uses the hot storage tier, for best performance, allows access over the public internet (with authentication). It will also enable the Blob storage service and create a Blob container, which will store the key/value pairs. The output parameter will show the storage account name after deployment. You will need this for the next step. Deploy the template using the following command:

  ```bash
  az deployment group create --resource-group rg-workshop --template-file separateStorageAccount.bicep
  ```

### Create a new Dapr state store component file

- Wait a minute or two until the deployment completes. After that, you should have a storage account. 
- Run this command to put the name of the storage account into a variable:
  ```bash
  STORAGE_ACCOUNT_NAME=$(az storage account list --resource-group rg-workshop --query '[0].name' --output tsv)
  echo $STORAGE_ACCOUNT_NAME
  ```
- The next step is to get authorization to access it. We can use the Account Key to get access to the storage account, which is a secret value that enables the owner to perform all storage operations. Create it by running this command:
  ```bash
  ACCOUNT_KEY=$(az storage account keys list --account-name $STORAGE_ACCOUNT_NAME --resource-group rg-workshop --query '[0].value' --output tsv)
  echo $ACCOUNT_KEY
  ```
- We now have the two values we need to create a valid Dapr state store component. To help you get started, we have created a template file which you can use as a starting point. Open the file `src/AskVantage/Aspire/AskVantage.AppHost/DaprComponents/statestore.yaml.template`. We will need to replace the existing state store file with this new version. Run the following command to do this:

  ```bash
  cd /workspaces/Workshop-Azure-AI/src/AskVantage/Aspire/AskVantage.AppHost/DaprComponents
  mv statestore.yaml statestore.yaml.bak
  ```
We have created a backup of the original Redis based component and replaced it with the Azure component. Now open the template file `` in VS Code.

  ```yaml
  apiVersion: dapr.io/v1alpha1
  kind: Component
  metadata:
    name: imageapistatestorecomponent
    namespace: default
    labels:
      app: imageapistatestorecomponent
  spec:
    type: state.azure.blobstorage
    version: v2
    metadata:
    - name: accountName
      value: "<storageAccountName>"
    - name: accountKey  
      value: "<accountKey>"
    - name: containerName
      value: "dapr-state"
    scopes:
    - image-api
  ```
- We need to replace the values for `accountKey` and `accountName` with the values we collected earlier. Copy and paste them into the document from the terminal. 

Alternatively, you can run this command which will do it for you:
  ```bash
  rm -f statestore.yaml
  sed -e "s#<storageAccountName>#$STORAGE_ACCOUNT_NAME#" -e "s#<accountKey>#$ACCOUNT_KEY#" statestore.yaml.template > statestore.yaml
  ```
- In VS Code ensure that the variables have been properly replaced. Your new `statestore.yaml` file should now look like this, but with different placeholder replacement values: 
  ```yaml
  apiVersion: dapr.io/v1alpha1
  kind: Component
  metadata:
    name: imageapistatestorecomponent
    namespace: default
    labels:
      app: imageapistatestorecomponent
  spec:
    type: state.azure.blobstorage
    version: v2
    metadata:
    - name: accountName
      value: "stworkshopzblabgkd44vghv"
    - name: accountKey
      value: "BASE64_CHARACTERS+SOME_MORE=="
    - name: containerName
      value: "dapr-state"
    scopes:
    - image-api
  ```
- If the placeholders have been replaced, it's now time to restart the application. In VS Code run the AppHost.
- From the 'Ports' tab, open the Aspire dashboard. 
- Open the Console Logs of the Dapr sidecar to verify everything works. Somewhere in the logs there should be a line similar to this:

`Component loaded: imageapistatestorecomponent (state.azure.blobstorage/v2)" app_id=imageapi instance=Mac.monsternet.local scope=dapr.runtime.processor type=log`

- Seeing this log line means that the Sidecar is now using a different plugin, which is built to work with Azure Storage instead of Redis. The main benefit here is that we only needed to change the configuration files, no code. This means that your Dapr application can run in multiple environments (Development, Staging, Production) with totally different storage implementations without requiring modifications or complicated `if/else` constructs in code.
This gives you a lot of flexibility. Moving to production