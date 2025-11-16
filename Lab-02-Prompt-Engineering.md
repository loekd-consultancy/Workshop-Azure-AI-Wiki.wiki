# Prompt engineering with Prompty

In this lab you will learn how to create and optimize your model prompts using the 'Prompty' extension of VS Code.

## Prerequisites
AI models can quickly become expensive when a lot of people use them together. To save on costs, we will start with using a local large language model (LLM) to build a prompt that works well for the application. The same prompt can later be used in Azure with Azure OpenAI and Azure AI Foundry when going to production.

To run the Frontend app locally, you will need the backend API to run as well. This API needs to have access to the LLM model. On top of that, the API will need access to the Azure Computer vision service that offers OCR functionality.

> Note that you could run an OCR service locally as well, but in this case we will not be doing this.

You can test the Askvantage solution yourself by using pictures that contain text. You are free to use your own or download the prepared test images from this location: [Test pictures](https://github.com/loekd-consultancy/Workshop-Azure-AI/tree/main/src/AskVantage/Apis/ImageApi/Pictures)

> Note: If you are going to use your own image, ensure they contain a **single** column of text.

## Aspire

Aspire is a tool that will help you run a local development environment in seconds. New developers joining the team can simply pull the repo and run the project. Aspire will take care of the dependencies and connections. For instance, it will configure the frontend so it's able to find the Image API. 
Also, it will configure the API with connection strings to the OCR service in Azure and the locally running LLM. It will even run this LLM for you by using a container with a tool called [Ollama](https://ollama.com). 

## Ollama

Ollama is a lightweight runtime that lets you run large language models (LLM's) locally with simple `ollama run` commands. In this lab, Aspire will start Ollama inside a container, pull a compatible model (e.g., Llama 3), and expose its HTTP endpoint so the Image API can talk to it.

## Launching the app

Open the file `/workspaces/Workshop-Azure-AI/src/AskVantage/Aspire/AskVantage.AppHost/Program.cs` and examine the startup code that wires everything together.

On startup the AppHost first injects environment variables to make the Aspire dashboard work inside Codespaces, such as binding the ASP.NET Core server to `http://localhost:18888` and allowing unsecured transport. 

Next, the AppHost adds a Redis container with a persistent lifetime and configures a Dapr state store that will use Redis. A local Ollama container is registered so the Image API can interact with the large‑language model and ask it to generate questions. The builder also pulls secrets like the OpenAI keys from configuration. Finally, the builder registers the ImageApi project (with a Dapr sidecar and environment variables) and the Frontend project. The call to `Build().Run()` starts everything. 

The result of this set‑up is an API that can talk to OCR and a local LLM, accompanied by a Blazor Frontend, wired together automatically.

## Configuration

Let's make sure the AppHost is configured to run Ollama locally.

Open the file `/workspaces/Workshop-Azure-AI/src/AskVantage/Aspire/AskVantage.AppHost/appsettings.json`
Ensure the content looks like this, replace the configuration file's content if needed:
```json
  {
    "Logging": {
      "LogLevel": {
        "Default": "Information",
        "Microsoft.AspNetCore": "Warning",
        "Aspire.Hosting.Dcp": "Warning"
      }
    },
    "OpenAI": {
      "RunLocal": true,
      "Endpoint": "http://questiongenerator/v1",
      "ApiKey": "NotNeeded"
    }
  }
```

## Debugging the project

In the left hand side menu, open `Run and Debug` again (or press `Ctrl+Shift+D` or `Command+Shift+D`). Next, in the dropdown on top, select the `Debug AppHost` launch profile and press the 'Play' button to launch the application.

This should run the frontend, the api and its dependencies.
The next step is to have a look at the Aspire dashboard, which is very useful to see if everything has started up properly.

From the `Ports` view, select the process running at port 18888 and click on the globe icon.

<img width="900" src="https://github.com/user-attachments/assets/2cace921-bc02-40c0-add5-7d566d84f768" />

This should open the Aspire Dashboard in a new browser tab.

<img width="900" src="https://github.com/user-attachments/assets/887df215-4621-472e-89a2-36468a8c3bb0" />

Check if your dashboard looks like the image above. Make sure all services are up and running. Note that the `questiongenerator` service in the image is `starting` and not `running`. It can take a few minutes to start this service for the first time.

<img width="900" src="https://github.com/user-attachments/assets/ff31ea44-68d3-4920-93c3-34f00461d162" />

Once the question generator service is running, go back to the `Ports` tab inside Visual Studio Code and open up `Frontend` at port 5223. 

Test the App by uploading an image, and generating some questions. As we are now using a local LLM, it can take a minute or two before you get back an answer. This is because we're using a GitHub Codespace with limited compute power.

After a while, you should see one or more questions similar to this:

<img width="900" src="https://github.com/user-attachments/assets/ce09428c-cae8-4fb4-b17c-6c14813d86e0" />

Make sure to leave the project running for the next steps!

## Running Prompty files

In this chapter you will learn how to work with Prompty files in multiple scenarios. The Prompty files capture the prompts, model and its parameters so they can be tested.

### Pull and test the model

The first step is to ensure that the LLM model you want to use is pulled into the Ollama container. You will need to find the name of this container by running the following command:

```
docker ps | grep questiongenerator
```

The name will have a random part, such as `questiongenerator-1869ba91`. Use the name in the following command by replacing the random number after `questiongenerator`:

```
docker exec -it questiongenerator-1869ba91 ollama pull llama3.2:1b
```

This `docker exec` command executes the Ollama CLI statement `ollama pull llama3.2:1b` inside the container.

An alternative to interacting with the local Ollama service inside the container is through its API. Check the `Ports` tab in Visual Studio Code to get the port number of the question generator container that is running in your Codespace. 

You can use the Ollama API to download another model by issuing a POST request with this command:

```bash
curl -X POST http://localhost:11434/api/pull -d '{"name": "qwen2.5:7b"}'
```

After the download completes, run this command to test the model:

```bash
curl -X POST http://localhost:11434/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen2.5:7b",
    "messages": [{"role": "user", "content": "Hello, are you working?"}],
    "max_tokens": 100
  }'
```

The output should look similar to this:

```json
{"id":"chatcmpl-96","object":"chat.completion","created":1761493676,"model":"qwen2.5:7b","system_fingerprint":"fp_ollama","choices":[{"index":0,"message":{"role":"assistant","content":"Hello! I'm here and ready to help. How can I assist you today?"},"finish_reason":"stop"}],"usage":{"prompt_tokens":35,"completion_tokens":18,"total_tokens":53}}
```
If you see this, everything works as expected.

### Examining the Prompty files

Within the projects, you can find 3 very similar prompty files in the folder `src/AskVantage/Apis/ImageApi/Prompts`:
  - The file [GenerateQuestions.local.prompty](src/AskVantage/Apis/ImageApi/Prompts/GenerateQuestions.local.prompty) is intended to be run locally using Ollama.
  - The file [GenerateQuestions.prompty](src/AskVantage/Apis/ImageApi/Prompts/GenerateQuestions.prompty) is intended to be run using Azure OpenAI.
  - The last file [GenerateQuestions.GitHub.prompty](src/AskVantage/Apis/ImageApi/Prompts/GenerateQuestions.GitHub.prompty) targets models running in GitHub, which you can use with a registered account.

- Open the 'local' prompty file on this location inside VS Code: `src/AskVantage/Apis/ImageApi/Prompts/GenerateQuestions.local.prompty`
  The file contains a few interesting sections. The most important one is the 'model' configuration. This specifies the LLM to use. We have chosen the `qwen2.5:7b` as a starting point. We define where Ollama is running the OpenAI endpoint, a token limit, and a temperature. 
  (By playing with these parameters, we can optimize the model for the best possible answers. You can do this later, first we will make sure everything works.)
  
  ```yaml
    model:
    api: chat
    configuration:
      type: openai
      base_url: http://localhost:11434/v1
      api_key: "don't need one"

    parameters:
      max_tokens: 3000
      temperature: 0.2
      model: qwen2.5:7b
  ```

  The second interesting section is where the system prompt is defined and the output format is specified:
  ```yaml
  system:
    You are an assistant that will help students learn. Students will upload text that was created by taking a photograph of a book. The text may contain typo's.
    You will create 3 relevant questions that the student will likely need to answer about the text. Also add the answers and if possible, a reference to where in the input the answer could be found.
    You will never make up any facts that aren't part of the text.    
    JSON Schema: [{"question": "some question", "answer": "the answer", "reference": "reference to answer"}]

  # Context
  The input text is "{{input_text}}".

  # Output
  The output format should be JSON. Return an array. Every element must include a question, answer and reference. All fields are strings.   
  Example:
  JSON
  [
    [{"question": "some question", "answer": "the answer", "reference": "reference to answer"}] 
  ]

  user:
  Please generate three new questions, answers and references for this text: "{{input_text}}".
  ```
  The system prompt tells the model how to behave, what to expect, and how to answer. You can see that we've provided it with an example response in the `output` definition. The 'user' part is where a chat user would normally type their question. In this case there is no flexibility in the user input, we are always asking the same question.


***
### Known issue in Prompty Extension

Sometimes the extension is a bit buggy, and it gives you error messages like this:
```txt
2025-10-27 15:56:01.389 [error] Error: undefined type isn't supported.
Call Stack: Error: undefined type isn't supported.
```
In that case, wait a few seconds and try again.


***


- Ensure that the **exact** same model you downloaded is defined as the value for `model` on line 16 of your prompty file.
   ```yaml
     parameters:
       max_tokens: 3000
       temperature: 0.2
       model: qwen2.5:7b
   ```
- There is a small 'play' button on the top right corner.
  <img width="162" height="132" alt="image" src="https://github.com/user-attachments/assets/80b4b758-9e34-45a0-9dcb-7b669bb61b19" />
  Press the button to run the test prompt defined on the bottom of the file.
- When asked to add or edit settings, make sure to add a configuration section like this:
  ```json
  "prompty.modelConfigurations": [
        {
            "name": "Generic"
        }
  ```
    <img width="442" height="179" alt="image" src="https://github.com/user-attachments/assets/c5eb9f99-9d44-483b-a4ca-db57adfb7f91" />

  - Select that configuration on the bottom right corner.
    <img width="312" height="85" alt="image" src="https://github.com/user-attachments/assets/a0b1eaf5-327a-4a31-8f07-743f0484e9dd" />

- Keep an eye on the 'output' tab in VS Code. It should first show this:

  ```txt
  2025-10-26 15:53:16.378 [info] Calling http://localhost:11434/v1/chat/completions
  ```

  After a while (maybe a minute), it should return output like this:
  ```json
  [
    {"question": "What are the main ingredients used in making spaghetti carbonara?", "answer": "eggs, cheese, pancetta, and black pepper", "reference": "Spaghetti carbonara is a classic Italian pasta dish made with eggs, cheese, pancetta, and black pepper."},
    {"question": "How many servings does this recipe make?", "answer": "Serves 2", "reference": "Serves 2."},
    {"question": "What should you do after cooking the spaghetti in the skillet with guanciale and fat?", "answer": "Splash in a little pasta water to cool the pan slightly, then pour in the egg-cheese mixture and toss vigorously to coat.", "reference": "Off the heat, add spaghetti to the skillet; toss with guanciale and fat. Splash in a little pasta water to cool the pan slightly. Pour in the egg-cheese mixture and toss vigorously to coat."}
  ]
  ```

### Using Prompty with GitHub models

You will have noticed that the models that are running inside Ollama work, but they are quite slow. Let's see if we can use hosted models to optimize the prompt and then port that back to the local prompt later. 

- Create a `.env` file with your GitHub token by running the following command:
  ```bash
  rm -f /workspaces/Workshop-Azure-AI/.env
  echo "GITHUB_TOKEN=$(gh auth token)" >> /workspaces/Workshop-Azure-AI/.env
  ```
  The Prompty extension supports reading variables from a .env file in the repository root. By creating this file, we can run models hosted by GitHub, and send a valid security token with the call.
- Next, open the file `src/AskVantage/Apis/ImageApi/Prompts/GenerateQuestions.GitHub.prompty`
- Execute the file. You should get an answer in the 'output' tab within a few seconds.
- In a new browser tab, visit the [GitHub Models page](https://github.com/marketplace/models) to see which models you can use.

### Experimenting with Prompt engineering
You will now make some changes to the prompt file and observe changes in the model's behavior.

- In the Prompty file, change the temperature from 0.2 into 1.0 and run the prompt. The output should have the same structure, but if you read the output questions, there's a good chance that they are not directly related to the text, like this:
```json
{"question": "What makes carbonara different to other pasta dishes?", "answer": "no cream", "reference": "Classic carbonara: no cream, garlic, onion, or butter."},
```
> Note that if you increase the temperature to 2.0, you will get random data as output. Give that a try too.

The model has used more creativity while answering. The risk here is that it will invent new 'facts' about the text. This is undesirable in this case. 
- Put the temperature to 0.0, run the prompt and see the differences. The questions and answers should be more factual, like this:
```json
{"question": "What is the cooking method for the spaghetti in the recipe?", "answer": "just shy of al dente", "reference": "Cook 200 g spaghetti until just shy of al dente."}
```

- Another important exercise is selecting the right model. In the Prompty file, change the value of `model: meta-llama-3.1-8b-instruct` into `model: gpt-4o-mini`
- Run the model again. You should see qood quality questions and answers.
- Read through the following section an run some experiments.

## Key learning points

### Temperature Effects:
- 0.0-0.3: Very consistent, factual outputs (good for structured data)
- 0.4-0.7: Balanced creativity and consistency
- 0.8-1.5: More creative but less predictable (can break JSON format)

### Top_p Effects:
- 0.05-0.2: Very conservative, predictable outputs (excellent for structured JSON)
- 0.2-0.5: Balanced creativity while maintaining format compliance
- 0.5-0.9: More creative question phrasing, may occasionally break format
- 0.9-1.0: Maximum creativity, higher risk of format violations

Interaction with Temperature:
- Low temp + Low top_p: Maximum consistency, minimal variation
- Low temp + High top_p: Slightly more creative while staying factual
- High temp + Low top_p: Controlled creativity within narrow token selection
- High temp + High top_p: Maximum creativity, highest format risk

Optimal Settings for Your Use Case:
- Production: temperature: 0.2-0.4, top_p: 0.1-0.3
- Controlled creative: temperature: 1.2, top_p: 0.2
- Creative: temperature: 0.7-1.0, top_p: 0.5-0.8

### Model Differences:
- GPT-4o-mini: Generally better at following JSON format constraints, faster responses
- Meta Llama 3.1: More creative responses, may need stronger prompts for structured output

### Prompt Engineering Tips:
- Be specific about format requirements
- Use system messages to set role and constraints
- Provide examples of desired output
- Use clear, unambiguous instructions
- Test with different temperature settings


## Bonus
A really nice way to quickly test multiple models, with different settings is to use the GitHub playground.
You can find it [here](https://github.com/marketplace/models/azure-openai/gpt-5/prompt)
- Click on 'Playground'
- Fill out the system prompt, user prompt, input text variable, and click 'run'.
- Open the sliders pop-up to experiment with temperature, etc.
