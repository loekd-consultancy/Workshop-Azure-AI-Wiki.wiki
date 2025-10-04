# Preparing your environment

In this lab you are going to prepare an environment for the workshop. 

The labs are designed to be run in your browser, using GitHub Codespaces. This requires you to have an active Team plan that allows you to use CodeSpaces. It incurs cost for compute and storage.

## Prerequisites
- Make sure you have a GitHub account. If you don't have one, create one [here](https://github.com/signup).
- Make sure you have an Azure subscription and Owner access to at least one resource group. If you don't have one, create one [here](https://azure-int.microsoft.com/en-us/pricing/offers/ms-azr-0044p/). You will need a credit card. Make sure to delete all Azure resources once you're done, or it will be charged.

## Running from GitHub Codespaces
You will use GitHub Codespaces to run a development machine in the Cloud. This way you do not have to setup anything on your laptop, other than a modern browser. 

Go to https://github.com/loekd-consultancy/Workshop-Azure-AI to find the repository for the workshop.
<img width="1023" height="447" alt="image" src="https://github.com/user-attachments/assets/52e6d6b2-7333-4cb3-8042-30148ff54d9b" />

- On this page you should find a drop down with '<> Code' on it. Select the CodeSpaces tab and the button with three dots. 
- Select '+ New with options'

<img width="994" height="562" alt="image" src="https://github.com/user-attachments/assets/fa2f0ae7-395c-42c2-9d1f-f0a19bbc6d0e" />

- On the next screen, select a region that is close to you.
- Select '4-Core' for Machine type.
- Press 'Create CodeSpace'.

The created CodeSpace will have all the extensions and tooling you need pre-installed. This is because we are using a combination of DevContainers and scripting to set up the environment.