# Preparing your environment

In this lab you are going to prepare an environment for the workshop. 

## Prerequisites
- You need an active GitHub account: if you don't have one, create one [here](https://github.com/signup).
- Make sure you have an Azure subscription and `Owner` access to at least one resource group. If you don't have one, create one [here](https://azure-int.microsoft.com/en-us/pricing/offers/ms-azr-0044p/). You will need a credit card. Make sure to delete all Azure resources once you're done, or it will be charged.

The labs are designed to be run using GitHub Codespaces. Codespaces incur cost for compute and storage. For this reason you need GitHub account with quota for Codespace usage. If you have a personal account you are able to use 60 core hours per month from the free plan. Alternatively, if your GitHub account is part of an organization, you need at least an active Team plan to be allowed to use Codespaces. Should your organizational GitHub account not include Codespace quota, you can create a new personal account and use the free plan.

## Running from GitHub Codespaces

You will use GitHub Codespaces to run a development machine from development containers hosted in the cloud by GitHub. The use of GitHub Codespaces requires only a modern browser and no setup on your laptop, 

Go to https://github.com/loekd-consultancy/Workshop-Azure-AI to find the repository for the workshop.

<img src="https://github.com/user-attachments/assets/52e6d6b2-7333-4cb3-8042-30148ff54d9b" />

On this page you should find a blue drop down with `<> Code` on it. Click it and select the `Codespaces` tab, followed by the button with three dots. See the red highlight in the picture below: 

![](https://github.com/user-attachments/assets/68218752-b056-4225-8bd6-a6ea6ab243bf)

Click the first menu option `+ New with options`.

<img width="985" height="599" alt="image" src="https://github.com/user-attachments/assets/4b4e9bbb-705b-4bc5-9048-ec271bfe81d9" />

On the next screen create a Codespace with the following configuration:

|Setting|Value|
|---|---|
|Branch|main|
|Dev container configuration|Azure-AI|
|Region|Pick one close to your location|
|Machine type|4-core|

The new Codespace will have all the extensions and tooling you need pre-installed. It uses a DevContainer definition and additional scripting to set up the environment.

## Getting started
GitHub Codespaces is a cloud development environment that clones your repository into a container hosting a remote development server. By default, a browser connects to the server and opens a Visual Studio Code-like development environment. You can navigate around the repository by using the `Explorer` to browse files, `Terminal` for CLI commands, `Run and Debug` view to build/run, and the `Ports` view to see forwarded services.

This Codespace has been configured specifically for the workshop. It contains all the tools you will need to do the labs later.
If you are wondering how we did this, examine the `devcontainer.json` file from the solution root: `.devcontainer/devcontainer.json`.
It has `features` that are scripts executed after the container was created. It has assigned named ports, so you can recognize them during debugging. Finally, it has added some extensions to editor to simplify development.

### Building and debugging
Get acquainted with your CodeSpace by building and running the solution we have prepared for you.
- First, open the file 'src/AskVantage/Apis/ImageApi/Controllers/QuestionController.cs' and click left of line number 28, to place a breakpoint in the code. It should appear as a red dot. This is the place where execution will halt, when we use this API to fetch persisted questions later.

- In the menu on the left hand side, select the 'play' button with a gear icon to open the 'Run and Debug' menu. 
  <img width="1146" height="685" alt="image" src="https://github.com/user-attachments/assets/1b7f0a8a-86a1-4627-88b7-26c863597c8f" />
- Select 'Debug AppHost' in the dropdown menu.
  <img width="1146" height="685" alt="image" src="https://github.com/user-attachments/assets/3f7a2228-d9e3-40de-ba49-1800c1b767e3" />
- Press the 'play' button to the left of the dropdown to start debugging.

### Network ports
On the bottom of your screen, there should be a tab named 'Ports'. During debugging, these ports will be mapped to apps running inside your CodeSpace environment. 
<img width="1769" height="577" alt="image" src="https://github.com/user-attachments/assets/a8dc29be-c8fc-4ef5-868b-9c21ae6322b1" />
- Click on the 'globe' icon next to 'imageapi-http' to open the API in a new browser tab. It should indicate that the page cannot be found. This is ok.
- In the address bar, append '/swagger' to the url to open the Swagger user interface, that allows you to explore the API operations that are available. 
- Press the blue 'GET' button to invoke the endpoint: `/api/Question`
- Click 'Try it out'
- Click 'Execute' 
  <img width="1451" height="597" alt="image" src="https://github.com/user-attachments/assets/01face68-c2aa-453f-b786-7dcd49643aa0" />
- If all goes well, VS Code should halt execution on line 28 of the API controller.
  <img width="826" height="478" alt="image" src="https://github.com/user-attachments/assets/7b1c05eb-a39a-4bfb-8dc2-3cd78fda3c24" />

The final things to know are for troubleshooting and cost saving purposes.

### Operations
- If you run into an issue with your CodeSpace, sometimes it helps to rebuild the container. Press `CTRL+SHIFT+P` or `COMMAND+SHIFT+P` on MacOs to open the command pallete. Type 'Codespaces: Rebuild Container' to rebuild. Your code changes won't be lost, so it's safe to do this.
- Running a CodeSpace costs money, once your monthly free credits have been used you will be charged. To minimize costs, shut down the CodeSpace if you are not using it. File changes will not be lost.

That's it, you now have a basic understanding of GitHub Codespaces!