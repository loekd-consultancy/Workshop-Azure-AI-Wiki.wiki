# Prompt engineering with Prompty

In this lab you will learn how to create and optimize your model prompts using the 'Prompty' extension of VS Code.

## Prerequisites
AI models can quickly become expensive when a lot of people use them together. To save on costs, we will start with using a local LLM to build a prompt that works well for the application. The same prompt can later be used in Azure with Azure OpenAI when going to production.

To run the Frontend app locally, it will need an API to run as well, and the API needs to have access to the LLM. On top of that, the API will need access to the Azure OCR service. 

> Note that you could run an OCR service locally as well, but in this case we will not be doing this.

Download the prepared test images here: 
https://github.com/loekd-consultancy/Workshop-Azure-AI/tree/main/src/AskVantage/Apis/ImageApi/Pictures

> Note that you can also use your own image if you want, ensure they contain a **single** column of text.

### .NET Aspire
.NET Aspire is a tool that will help you run a local development environment in seconds. New developers joining the team can simply pull the repo and run the project. Aspire will take care of the dependencies and connections. For instance, it will configure the frontend so it's able to find the Image API. 
Also, it will configure the API with connection strings to the OCR service in Azure and the locally running LLM. It will even run this LLM for you. It will use a container to do so. The container will run a tool called [Ollama](https://ollama.com). 

### Ollama
Ollama is a lightweight runtime that lets you run large language models (LLM's) locally with simple `ollama run` commands. In this lab, Aspire will start Ollama inside a container, pull a compatible model (e.g., Llama 3), and expose its HTTP API so the Image API can talk to it.

### Launching the app
- Open the file `/workspaces/Workshop-Azure-AI/src/AskVantage/Aspire/AskVantage.AppHost/Program.cs` and examine the code that wires everything up.  

When the AppHost runs it first injects a few environment variables to make the dashboard work inside CodeSpaces, such as binding the ASP.NET Core server to http://localhost:18888 and allowing unsecured transport. 

It then adds a Redis container with a persistent lifetime and configures a Dapr state store that will use Redis. A local Ollama container is registered so the Image API can ask a large‑language model questions, and the builder pulls secrets like the OpenAI keys from configuration.

Finally, the builder registers the ImageApi project (with a Dapr sidecar and environment variables) and the Frontend project, it then calls Build().Run() to start everything. 
Thanks to this set‑up, you get an API that can talk to OCR and a local LLM, plus a Blazor Frontend, all wired together automatically.

#### Configuration
Make sure the AppHost is configured to run Ollama locally.
- Open the file `/workspaces/Workshop-Azure-AI/src/AskVantage/Aspire/AskVantage.AppHost/appsettings.json`
- Replace the configuration file content with this content:
  ```json
  {
    "Logging": {
      "LogLevel": {
        "Default": "Information",
        "Microsoft.AspNetCore": "Warning",
        "Aspire.Hosting.Dcp": "Warning"
      }
    },
    "ConnectionStrings": {
      "openAiConnection": "Endpoint=https://oaiacct.openai.azure.com/;Key={OpenAI__ApiKey};"
    },
    "OpenAILocal": {
      "RunLocal": true,
      "Endpoint": "http://questiongenerator/v1",
      "ApiKey": "NotNeeded"
    }
  }
  ```

#### Debug the project

- In the left hand side menu, open 'Run and Debug' (or press `CTRL+SHIFT+D` or `COMMAND+SHIFT+D`).
- In the dropdown on top, select the 'Debug AppHost' launch profile.
- Press the 'Play' button to the left of that dropdown menu, to launch the Application.

This should run the frontend, the api and its dependencies.
The next step is to have a look at the Aspire dashboard, which is very useful to see if everything has started up properly.

- Open the Command Palette by pressing `CTRL+SHIFT+P` or `COMMAND+SHIFT+P`.
- Type 'ports' and select 'Ports: Focus on Ports View' and press the Enter/Return key.
- In the Ports view, select the process running at port 18888 and click on the 'globe' icon.
  <img width="1306" height="214" alt="image" src="https://github.com/user-attachments/assets/2cace921-bc02-40c0-add5-7d566d84f768" />
- This should open the Aspire Dashboard in a new browser tab.
  <img width="1912" height="721" alt="image" src="https://github.com/user-attachments/assets/887df215-4621-472e-89a2-36468a8c3bb0" />

- Check if your dashboard looks like the image above. Make sure all services are up and running. Note that the 'questiongenerator' service in the image is 'starting' and not 'running'. It can take a few minutes to start this service for the first time.

  <img width="1912" height="307" alt="image" src="https://github.com/user-attachments/assets/ff31ea44-68d3-4920-93c3-34f00461d162" />

- Once your 'questiongenerator' service is running, go back to the 'Ports' tab inside VS Code and open up the Frontend at port 5223, by selecting it and clicking on the 'globe' icon. 
- Test the App by uploading an image, and generating some questions. As we are now using a local LLM, it can take a minute or two before you get back an answer. This is because we're using a GitHub CodeSpace with little power.
- After a while, you should see one or more questions similar to this:
  <img width="1546" height="994" alt="image" src="https://github.com/user-attachments/assets/ce09428c-cae8-4fb4-b17c-6c14813d86e0" />



