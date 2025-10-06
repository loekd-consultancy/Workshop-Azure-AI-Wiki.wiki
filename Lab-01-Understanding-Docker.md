# Understanding Docker
In this lab you will learn the basics about Containers and the Docker CLI. 

## Terminal
- Make sure you have VS Code open. Stop the debugger if it's running.
- Use `CTRL+SHIFT+P` or `COMMAND+SHIFT+P` to open the command palette.
- Type 'terminal' 
- Select 'Create New Terminal (With Profile)'
- Select 'bash'

This should open a new terminal tab, at the bottom of your screen.

- Use the following command to see running containers:
```bash
docker ps
```
Even though you haven't started any yourself, there are some running containers. The output should look similar to this:
<img width="743" height="214" alt="image" src="https://github.com/user-attachments/assets/7cb356e2-3773-4222-9480-7e24460cdd8a" />

The running containers were put there by installing and initializing Dapr.

- Navigate to the Frontend project and examine the contents of the directory:
```bash
cd /workspaces/Workshop-Azure-AI/src/AskVantage/AskVantage.Frontend
ls
```

The output should be similar to this:
```txt
appsettings.Development.json  appsettings.json  AskVantage.Frontend.csproj  bin  Components  Dockerfile  obj  Program.cs  Properties  Services  wwwroot
```
One of the files is named 'Dockerfile'. We will be using this file to build a local container image that contains the Frontend project.

The command to do this is `docker build`, but we need to make sure it's run from the correct directory, so the Frontend project's dependency 'AskVantage.Frontend.Client' is also available to the Docker daemon and put into the image.

Move to the 'src' directory and build the container image:

```bash
cd /workspaces/Workshop-Azure-AI/src
docker buildx build -t frontend:v1 -f ./AskVantage/AskVantage.Frontend/Dockerfile .
```

Building an image can take a few minutes, while your machine is working on it, open up the Dockerfile to see the recipe that builds the container image. Open this file: `/workspaces/Workshop-Azure-AI/src/AskVantage/AskVantage.Frontend/Dockerfile`

This is a multi-stage Dockerfile that first copies the files to the 'base' image, then uses a containerized compiler 'build' to build a release version of the Frontend. Finally it copies the artifacts to a new image 'final'.

If all is well, you should now have a local container image with a compiled version of the Frontend project.


