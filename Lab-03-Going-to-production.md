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

- You have now successfully replaced the state store used by the Dapr sidecar, by replacing one Redis container with another. But there's more you can do. You can also use a more persistent state store, like an Azure Storage container.