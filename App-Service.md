In this guide you will learn how to:
- Create a container image for your application.
- Push the image to a container registry.
- Deploy the image to Azure App Service.

## Prerequisites

- [Docker](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-docker) and [Azure App Service](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azureappservice) extensions must be installed.
- The application must be configured to run as container. Please refer [Create a sample ASP Net Core application](ASP-Net-Core) for an example.
- Access to a Container Registry.
- An Azure subscription.

## Create the application image 
1. Open the project in VS Code.

2. Open Command Palette (`F1`) and use `Docker Images: Build Image...` command to build the image.

    ![Build container image](images/command-build-image.png)

    This command will build the image and the image name will be 
    displayed in the Terminal window output.

    ![Build image output](images/terminal-output-build-image.png)

## Push the image to container registry
Before deploying the image to an App Service, the image must be uploaded to a container registry. The image can be uploaded to either [Azure Container Registry (ACR)](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-get-started-portal) or [Docker Hub](https://hub.docker.com/).

1. Open the Docker explorer and select 'Connect Registry...' icon under Registies group and follow the prompt. Choose the provider (Azure or Docker Hub) and provide the credential to connect to the registry.

    ![Connect to Registry](images/explorer-connect-registry.png)

2. Now the registry endpoint is visible under Registries.

   ![Registries](images/explorer-registries.png)

3. Tag the image
    - The image built in previous section will appear in the Docker explorer under Images section. Right click and choose "Tag..."

        ![Tag image](images/explorer-tag-image.png)
    - Specify the new name `[registry or username]/[image name]:[tag]` (registry name for ACR and username for docker hub) and complete the tag action.

4. The newly tagged image will show up in the Docker explorer under the specified registry group. Select this image and choose "Push..."

    ![Push image](images/explorer-push-image.png)

## Deploy the image to Azure App Service
In the previous section, the image is pushed to a remote container registry. Now deploy this image to Azure App Service.
1. In Docker explore, navigate to your image under Registries, right-click on the tag, and select "Deploy Image To Azure App Service..."

    ![Deploy to Azure App Service](images/explorer-deploy-to-app-service.png)

2. When prompted, provide the values for the App Servic
    - New web app name: The name must be unique across Azure.
    - Resource group: Select an existing resource group or create a new one. (A Resource Group is essentially a named collection of an application's resources in Azure.)
    - App Service plan: Select an existing App Service Plan or create a new one. (An App Service Plan defines the physical resources that host the website. You can use a basic or free plan tier for this tutorial.)

3. When deployment is complete, Visual Studio Code shows a notification with the website URL

    ![Deployment complete notification](images/notification-appservice-deployment.png)

4. You can also see the results in the Output panel of Visual Studio Code, in the Docker section

    ![Deployment completr output](images/output-appservice-deployment.png)

5. To browse the deployed website, you can Ctrl+Click the URL in the Output panel. The new App Service also appears in the Azure explorer in Visual Studio Code under the App Service section, where you can right-click the website and select Browse Website