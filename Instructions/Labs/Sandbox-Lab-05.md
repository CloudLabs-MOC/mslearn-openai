# Lab 05: Generate images with a gpt-image-1-mini model

## Estimated Duration: 60 minutes

## Lab scenario
Azure OpenAI in Microsoft Foundry includes an image-generation model named gpt-image-1-mini. You can use this model to submit natural language prompts that describe a desired image, and the model will generate an original image based on the description you provide.

In this exercise, you'll use a gpt-image-1-mini model to generate images based on natural language prompts.

## Lab objectives
In this lab, you will complete the following tasks:

- Task 1: Provision a Microsoft Foundry resource
- Task 2: Explore image-generation in the gpt-image-1-mini playground
- Task 3: Use the REST API to generate images
- Task 3.1: Prepare the app environment
- Task 3.2: Configure your application
- Task 3.3: View application code
- Task 4: Run the app

### Task 1:  Provision a Microsoft Foundry resource

In this task, you'll create an Azure resource in the Azure portal, selecting the Microsoft Foundry service and configuring settings such as region and pricing tier. This setup allows you to integrate OpenAI's advanced language models into your applications.

1. In the **Azure portal**, search for **Microsoft Foundry (1)** and select **Microsoft Foundry (2)** from the results.

   ![](../media/L5T1S1-1209.png)

1. On the **Microsoft Foundry** page, make sure **Overview (1)** is selected, then click **Create a Foundry resource (2)**.

   ![](../media/L5T1S2-1209.png)

1. Create a **Foundry** resource using the settings below, then click **Review + create (6)**, leaving all other options at their defaults.

    - Subscription: **Default Subscription (1)**

    - Resource group: **openai-<inject key="Deployment-id" enableCopy="false"></inject> (2)**

    - Name: **OpenAI-Lab05-<inject key="Deployment-id" enableCopy="false"></inject> (3)**

    - Region: **<inject key="Region" enableCopy="false"></inject> (4)**

    - Default project name: **proj-default (5)**

      ![](../media/L5T1S3-1209.png)

1. Under the **Review + create** tab, click on **Create**.

1. Wait for the deployment to complete, then click **Go to resource (1)** to open the new Foundry resource.

      ![](../media/L5T1S5-1209.png)

1. To capture the Keys and Endpoints values, on **OpenAI-Lab05-<inject key="Deployment-id" enableCopy="false"></inject>** blade:

    - On the left navigation menu, expand **Resource Management** and select **Keys and Endpoint (1)**.

    - Copy **Key 1 (2)** and ensure to paste it in a text editor such as notepad for future reference.

    - Select **OpenAI (3)**, copy the **Endpoint (4)** API URL by clicking on copy to clipboard. Paste it in a text editor such as notepad for later use.

        ![](../media/L5T1S6-1209.png "Keys and Endpoints")

<validation step="4cf796e3-726b-424f-8140-a104961c0f0d" />

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you can proceed to the next task.
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help you out.

## Task 2: Explore image generation in the gpt-image-1-mini playground

In this task, you will use the gpt-image-1-mini playground in the Microsoft Foundry portal to experiment with image generation.

1. On the **Overview** page of your Foundry resource, click **Go to Foundry portal (1)**. The **Microsoft Foundry portal** opens in a new tab.

      ![](../media/L5T2S1-1209.png)

1. On the project home page, click **View deployments (1)**.

    ![](../media/L5T2S2-1209.png)

1. On Deployments tab, click **Deploy (1)**, and choose **Deploy a base model (2)**.

     ![](../media/L5T2S3-1209.png)

1. Then, search **gpt-image-1-mini (1)** and choose **gpt-image-1-mini (2)**.

     ![](../media/L5T2S4-1209.png)

1. On the gpt-image-1-mini page, click on **Deploy (1)**, then select **Custom settings (2)**.

    ![](../media/L5T2S5-1209.png)

1. Within the **Deploy gpt-image-1-mini** pop-up interface, enter the following details:

      - Deployment name: **gpt-image-1-mini (1)**

      - Deployment type: **Global Standard (2)**

      - Requests per Minute Rate Limit: **3 (3)**

      - Guardrails: **DefaultV2 (4)**

      - Click on **Deploy (5)**

        ![](../media/L5T2S6-1209.png)

1. When the deployment completes, the **Playground** tab of **gpt-image-1-mini** opens. Enter a description of an image you'd like to generate in the **Describe the image you want to generate (1)** box (for example, `An elephant on a skateboard`), and then select **Generate (2)**.

      ![](../media/L5T2S7-1209.png)

1. After a few seconds, review the **resulting image (3)**.

      ![](../media/L5T2S8-1209.png)

      > **Note:** If you receive a **PermissionDenied** error, assign the required roles to your lab user by performing the following steps:
      >- In the Azure portal, navigate to your **OpenAI-Lab05-<inject key="DeploymentID" enableCopy="false"></inject>** foundry resource.
      >-  From the left menu, select **Access control (IAM)**, then select **+ Add** > **Add role assignment**.
      >- On the **Role** tab, search for and select **Cognitive Services OpenAI User**, then select **Next**.
      >- On the **Members** tab, keep **User, group, or service principal** selected, then click **+ Select members**.
      >- Search for and select your lab user **<inject key="AzureAdUserEmail"></inject>**, then click **Select**.
      >- Select **Review + assign**, then select **Review + assign** again.
      >- Repeat steps 2 to 6 to assign the **Cognitive Services User** role to the same user.
      >- Wait **5 to 10 minutes** for the role assignments to take effect, then refresh the Foundry portal and generate the image again.

1. Modify the prompt to provide a more specific description. For example, `An elephant on a skateboard in the style of Picasso` **(1)**. Then **Generate (2)** the new image.

      ![](../media/L5T2S9-1209.png)

1. Review the **result (3)**.

      ![](../media/L5T2S10-1209.png)

      > **Note:** The image may appear differently than shown in the screenshot.

## Task 3: Use the REST API to generate images

The Azure OpenAI service provides a REST API that you can use to submit prompts for content generation, including images generated by a gpt-image-1-mini model.

### Task 3.1: Prepare the app environment

In this task, you will use a simple Python or C# app to generate images by calling the REST API and running the code in the Cloud Shell console interface within the Azure portal.

1. In the [Azure portal](https://portal.azure.com?azure-portal=true), select the **[>_]** (*Cloud Shell*) button at the top of the page to the right of the search box. If the button isn't visible, select **... (1)** in the top bar and then select **Cloud Shell (2)**. A Cloud Shell pane will open at the bottom of the portal.

    ![Screenshot of starting Cloud Shell from the portal top bar.](../media/L5T3S1-1209.png)

    > **Note:** If a **Cloud Shell timed out** pop-up appears, click **Reconnect**.

1. The first time you open the Cloud Shell, you may be prompted to choose the type of shell you want to use (*Bash* or *PowerShell*). Select **Bash (1)**. If you don't see this option, skip the step.

     ![](../media/L5T3S2-1209.png)

1. Within the **Getting started** page, select **Mount storage account (1)**, select your **Subscription (2)** from the dropdown and click **Apply (3)**.

     ![](../media/L5T3S3-1209.png)

1. On the **Mount storage account** screen, select **I want to create a storage account (1)** and click on **Next (2)**.

    ![](../media/L5T3S4-1209.png)

1. Provide the following details:

    - **Subscription**: Default - Pre-assigned subscription **(1)**.
    - **Resource group**: **openai-<inject key="Deployment-id" enableCopy="false"></inject> (2)**
    - **Region**: Select **<inject key="Region" enableCopy="false"></inject>  (3)**
    - **Storage account name**: **storage<inject key="Deployment-id" enableCopy="false"></inject> (4)**
    - **File share**: **none (5)**
    - Click **Create (6)**

      ![](../media/L5T3S5-1209.png)

1. When the Bash prompt appears, run the below commands one at a time to remove any old copy of the lab files and clone the repository **(1)**. Then move into the folder for your language **(2)** as described in the next step.

    ```
    rm -r mslearn-openai -f
    ```

    ```
    git clone https://github.com/CloudLabs-MOC/mslearn-openai
    ```

    ![](../media/L5T3S6-1209.png)

1. Navigate to the folder for the language of your preference by running the appropriate command.

    **C#**

    ```bash
    cd mslearn-openai/Labfiles/05-image-generation/CSharp

    ```

    **Python**

    ```bash
    cd mslearn-openai/Labfiles/05-image-generation/Python

    ```

1. Use the following command to open the built-in code editor and see the code files you will be working with.

    ```bash
    code .
    ```

    The editor opens above the terminal **(1)** and lists the files in the folder **(2)**.

    ![](../media/L5T3S7-1209.png)

### Task 3.2: Configure your application

In this task, you will use a configuration file in the application to store the details needed to connect to your Azure OpenAI service account.

1. In the code editor, select the configuration file for your app **(1)**, depending on your language preference.

    - C#: `appsettings.json`
    - Python: `.env`

2. Update the configuration values to include the **Endpoint**, **Key1** and **Deployment name: gpt-image-1-mini** for your Foundry resource **(2)**. Then press **Ctrl+S** to save the file (or right-click the file in the left pane and select **Save**).

    - C#: `AzureOAIEndpoint`, `AzureOAIKey`, `AzureOAIDeployment`
    - Python: `AZURE_OAI_ENDPOINT`, `AZURE_OAI_KEY`, `AZURE_OAI_DEPLOYMENT`

    ![](../media/L5T3S8-1209.png)

    > **Tip:** You can adjust the split at the top of the cloud shell pane to see the Azure portal and get the endpoint and key values from the **Keys and Endpoint** page for your Azure OpenAI service.

3. If you are using **Python**, you'll also need to install the **python-dotenv** package used to read the configuration file. In the console prompt pane, ensure the current folder is **~/mslearn-openai/Labfiles/05-image-generation/Python**. Then enter this command:

    ```bash
    pip install --user python-dotenv
    ```

    ![](../media/L5T3S9-1209.png)

    > **Note:** The **requests** package that the app uses is already installed in Cloud Shell.

1. If you're using **C#**, select **generate_image.csproj (1)** in the editor, delete the existing code, replace it with the following code, and then press **Ctrl+S** to save the file. This sets the project to **.NET 9 (2)**, the SDK version that's installed in Cloud Shell, so you don't need to install another SDK. If you're using Python, skip this step.

    ```xml
    <Project Sdk="Microsoft.NET.Sdk">

      <PropertyGroup>
        <OutputType>Exe</OutputType>
        <TargetFramework>net9.0</TargetFramework>
        <ImplicitUsings>enable</ImplicitUsings>
        <Nullable>enable</Nullable>
      </PropertyGroup>

      <ItemGroup>
        <PackageReference Include="Microsoft.Extensions.Configuration" Version="9.0.0" />
        <PackageReference Include="Microsoft.Extensions.Configuration.Json" Version="9.0.0" />
      </ItemGroup>

      <ItemGroup>
        <None Update="appsettings.json">
          <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
        </None>
      </ItemGroup>

    </Project>
    ```

    ![](../media/L5T3S11-1209.png)

    > **Note:** The app calls the REST API directly with **HttpClient**, so it doesn't need the **Azure.AI.OpenAI** package.

### Task 3.3: View application code

In this task, you will explore the code used to call the REST API and generate an image.

1. In the code editor pane, select the main code file for your application:

    - C#: `Program.cs`
    - Python: `generate-image.py`

2. Review the code that the file contains, noting the following key features:

    - The code makes HTTPS requests to the endpoint for your service, including the key for your service in the **api-key** header. Both of these values are obtained from the configuration file.
    - The request is sent to the **images/generations** REST endpoint of your **gpt-image-1-mini** deployment **(1)**.
    - The request body **(2)** includes the following data:
        - The user-provided **prompt** that describes the image to be generated
        - The number of images to be generated (**n**, in this case 1)
        - The resolution (**size**) of the image to be generated (1024x1024)
        - The **quality** of the image (high)
    - The model returns the result of a single **POST** request **(3)**, so the code doesn't need to poll for the result. The response contains the image as base64-encoded data (**b64_json**), which the code decodes and saves as a PNG file named **generated_image_&lt;timestamp&gt;.png** in the app folder.

    **Python** (`generate-image.py`):

    ![](../media/L5T3S10-1209.png)

    **C#** (`Program.cs`) builds the same request body **(1)** and sends the **POST** request **(2)**:

    ![](../media/L5T3S12-1209.png)

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you can proceed to the next task.
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help you out.

<validation step="48358d2a-9f3e-465b-a127-f32f0aa3a33c" />

## Task 4: Run the app

In this task, you will run the reviewed code to generate some images.

1. In the Cloud Shell bash terminal, navigate to the folder for your preferred language.

1. In the console prompt pane, enter the appropriate command to run your application:

    **C#**

    ```bash
   dotnet run
    ```

    **Python**

    ```bash
    python generate-image.py
    ```

1. In the **terminal**, when prompted with **Enter a prompt to request an image**, type the prompt **“A giraffe flying a kite” (1)** and press **Enter**. Once the request is processed, the generated image file is saved automatically and the **file path of the generated image (2)** is displayed.

    - **Python:**

         ![](../media/L5T4S1-1209.png)

    - **C#:**

         ![](../media/L5T4S2-1209.png)

1. Copy the file path of the generated image. Then, in the Cloud Shell toolbar, select **Manage files (1)** and select **Download (2)**.

   ![](../media/L5T4S3-1209.png)

1. In the **Download a file** window, enter the generated file path **(1)** and click **Download (2)** to download the image file to your system.

    ![](../media/L5T4S4-1209.png)

1. After the download begins, click **Click here to download your file** to open the downloaded image from the browser.

    ![](../media/Dall12.png)

1. In the **browser Downloads panel**, locate the downloaded file and click **Open file** to view the generated image.

    ![](../media/Dall13.png)

1. The generated image will open in the viewer, displaying the result based on the prompt **“A giraffe flying a kite.”**

    ![](../media/Dall15.png)

## Summary

In this lab, you have accomplished the following:
-   Provisioned a Microsoft Foundry resource and deployed a gpt-image-1-mini model.
-   Generated images from natural language prompts in the gpt-image-1-mini playground.
-   Used the REST API from a Python or C# app to generate and save an image.

### You have successfully completed the lab.
