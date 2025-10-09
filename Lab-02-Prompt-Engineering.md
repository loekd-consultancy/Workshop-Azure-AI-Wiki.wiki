# Prompt engineering with Prompty

In this lab you will learn how to create and optimize your model prompts using the 'Prompty' extension of VS Code.

## Prerequisites
AI models can quickly become expensive when a lot of people use them together. To save on costs, we will start with using a local LLM to build a prompt that works well for the application. The same prompt can later be used in Azure with Azure OpenAI when going to production.

To run the Frontend app locally, it will need an API to run as well, and the API needs to have access to the LLM. On top of that, the API will need access to the Azure OCR service. 

> Note that you could run an OCR service locally as well, but in this case we will not be doing this.

### .NET Aspire
.NET Aspire is a tool that will help you run a local development environment in seconds. New developers joining the team can simply pull the repo and run the project. Aspire will take care of the dependencies and connections. For instance, it will configure the frontend so it's able to find the Image API. 
Also, it will configure the API with connection strings to the OCR service in Azure and the locally running LLM. It will even run this LLM for you. It will use a container to do so. The container will run a tool called [Ollama](https://ollama.com). 

### Ollama
Ollama is a lightweight runtime that lets you run large language models (LLM's) locally with simple `ollama run` commands. In this lab, Aspire will start Ollama inside a container, pull a compatible model (e.g., Llama 3), and expose its HTTP API so the Image API can talk to it.

