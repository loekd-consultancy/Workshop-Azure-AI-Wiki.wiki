# Dapr

In AskVantage, we are using Dapr as a layer of abstraction between a state store service in code, and a concrete state store implementation.

## Dapr in code
To understand how Dapr state storage works, we need to inspect a few files.
- Open the file `src/AskVantage/Apis/ImageApi/Services/DaprTextStateService.cs`. This file contains a service that operates on the `DaprClient`. This client uses GRPC to talk to the Dapr sidecar. 
Whenever we want to fetch, delete or store some state as a key/value pair, we can use the `DaprClient` for that. 

- Inspect the code to understand some of its operations:
  - Fetch: `public async Task<IEnumerable<TextState>> GetAllTexts(CancellationToken cancellationToken)`
  - Delete: `public async Task DeleteSingleText(string key, CancellationToken cancellationToken)`
  - Save: `public async Task SaveText(TextState text, CancellationToken cancellationToken)`

- Also, look at this line on top of the class definition:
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

  