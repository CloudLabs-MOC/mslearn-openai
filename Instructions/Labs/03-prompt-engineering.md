# Lab 03: Utilize prompt engineering in your app

### Estimated Duration: 60 Minutes

## Lab scenario

When working with the Azure OpenAI Service, how developers shape their prompt greatly impacts how the generative AI model will respond. Azure OpenAI models are able to tailor and format content, if requested in a clear and concise way. In this exercise, you'll learn how different prompts for similar content help shape the AI model's response to better satisfy your requirements.

In the scenario for this exercise, you will perform the role of a software developer working on a wildlife marketing campaign. You are exploring how to use generative AI to improve advertising emails and categorize articles that might apply to your team. The prompt engineering techniques used in the exercise can be applied similarly for a variety of use cases.

## Lab objectives

In this lab, you will complete the following tasks:

- Task 1: Provision a Microsoft Foundry resource
- Task 2: Deploy a model
- Task 3: Apply prompt engineering in the agent playground
- Task 4: Set up an application in Cloud Shell
- Task 5: Configure your application
- Task 6: Run your application

### Task 1: Provision a Microsoft Foundry resource

In this task, you'll create an Azure resource in the Azure portal by selecting the Microsoft Foundry service and configuring settings such as the region and pricing tier. This setup allows you to integrate OpenAI's advanced language models into your applications.

1. In the **Azure portal**, search for **Microsoft Foundry (1)** and select **Microsoft Foundry (2)** under **Services**.

   ![](../media/L3T1S1-1209.png)

1. On the **Microsoft Foundry** overview page, select **Create a Foundry resource**.

   ![](../media/L3T1S2-1209.png)

1. On the **Basics** tab, create a **Foundry** resource using the settings below, then click **Review + create (6)**, leaving all other options at their defaults.
    
    - Subscription: **Default Subscription (1)**
    
    - Resource group: **openai-<inject key="Deployment-ID" enableCopy="false"></inject> (2)**
    
    - Name: **OpenAI-Lab03-<inject key="Deployment-ID" enableCopy="false"></inject> (3)**

    - Region: **<inject key="Region" enableCopy="false"></inject> (4)**

    - Application insights: Leave it as **None**
    
    - Default project name: **proj-default (5)**
  
      ![](../media/L3T1S3-1209.png)

1. Under the **Review + create** tab, click on **Create**.

1. Wait for the deployment to complete. Click on **Go to resource** to navigate to the deployed Foundry resource in the Azure portal.

      ![](../media/L3T1S4-1209.png)

1. To capture the Keys and Endpoints values, on the **OpenAI-Lab03-<inject key="Deployment-ID" enableCopy="false"></inject>** blade:

    - On the left navigation menu, expand **Resource Management** and select **Keys and Endpoint (1)**.
    
    - Copy **KEY 1 (2)** using the copy to clipboard icon and paste it into a text editor such as Notepad for future reference.
    
    - Select the **OpenAI (3)** tab and copy the **Language APIs** endpoint **(4)** by clicking on copy to clipboard. Paste it in a text editor such as Notepad for later use.

        ![](../media/L3T1S5-1209.png "Keys and Endpoints")

<validation step="3af754c5-e7ba-4643-948a-fa7650c2e53e" />

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you can proceed to the next task. 
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help you out.

### Task 2: Deploy a model

In this task, you'll deploy a specific AI model instance within your Microsoft Foundry resource to integrate advanced language capabilities into your applications.

1. On the **Overview** page of the Foundry resource, click on **Go to Foundry portal**, which will navigate to **Microsoft Foundry**.

    ![](../media/L3T2S1-1209.png)

1. On the Foundry portal home page, click **View deployments** under **Use a model**.

    ![](../media/L3T2S2-1209.png)
    
1. On the **Deployments** tab, click **Deploy (1)**, and choose **Deploy a base model (2)**.

    ![](../media/L3T2S3-1209.png)

1. In the model catalog, search for **gpt-5-mini (1)** in the search bar, and then select **gpt-5-mini (2)**.

     ![](../media/L3T2S4-1209.png) 

1. On the **gpt-5-mini** details page, click **Deploy (1)**, and then select **Custom settings (2)**.

   ![](../media/L3T2S5-1209.png)

1. Within the **Deploy gpt-5-mini** pop-up interface, enter the following details:

    - **Deployment name**: **text-turbo (1)**

    - **Deployment type**: **Global Standard (2)**

    - **Tokens per Minute Rate Limit**: **15000 (3)**

    - **Guardrails**: **DefaultV2 (4)**

    - Click on **Deploy (5)**

         ![](../media/L3T2S6-1209.png)

1. Once the deployment is created, the **text-turbo** deployment opens in the playground. You will use this deployment in the next task.
    
<validation step="fc4ff6f5-ab01-4991-8e87-980284dba951" />

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you can proceed to the next task. 
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help you out.


### Task 3: Apply prompt engineering in the agent playground

In this task, you will save the deployment as an agent and examine how prompt engineering improves model responses in the agent playground by experimenting with different instructions and prompts, such as writing Python code.

1. In the **text-turbo** deployment playground, select **Save as agent**.

    ![](../media/L3T3S1-1209.png)

    >**Note:** If you see a message that you don't have permission to create agents in this project, click **Assign me**. Wait for 5 minutes, refresh the page, and then select **Save as agent** again.

     ![](../media/L3T3S2-1209.png)

1. On the **Create an agent** pop-up, enter the Agent name as **text-turbo-agent (1)** and click **Create and open playground (2)**.

    ![](../media/L3T3S3-1209.png)

1. In the agent **Playground (1)**, verify that **text-turbo** is selected as the **Model (2)**.

     ![](../media/L3T3S4-1209.png)

1. Ensure that the **Instructions (1)** box contains the following statement: **You are an AI assistant that helps people find information.** If you change the text, select **Save (2)**.

     ![](../media/L3T3S5-1209.png)

1. In the **Message the agent...** box of the **Chat** pane, submit the following prompt:

    ```prompt
    What kind of article is this?
    ---
    Severe drought likely in California
    
    Millions of California residents are bracing for less water and dry lawns as drought threatens to leave a large swath of the region with a growing water shortage.
    
    In a remarkable indication of drought severity, officials in Southern California have declared a first-of-its-kind action limiting outdoor water use to one day a week for nearly 8 million residents.
    
    Much remains to be determined about how daily life will change as people adjust to a drier normal. But officials are warning that the situation is dire and could lead to even more severe limits later in the year.
    ```

1. The response describes the article. However, suppose you want a more specific format for article categorization.
  
    ![](../media/L3T3S6-1209.png)

    >**Note:** The **gpt-5-mini** model is a reasoning model, so the response includes a collapsible **Thought for ... seconds** section before the answer. You can expand it to see how the model reasoned about the prompt.

1. In the **Instructions (1)** box, replace the existing text with the following statement: **You are a news aggregator that categorizes news articles.** and select **Save (2)**.

     ![](../media/L3T3S7-1209.png)

    >**Note:** Until you save the agent, the chat pane shows the message **Please save your agent before interacting**. Each time you select **Save**, a new version of the agent is created.

1. Select the **New chat** icon at the top right of the **Chat** pane, and then resubmit the following prompt:

    ```prompt
    What kind of article is this?
    ---
    Severe drought likely in California
    
    Millions of California residents are bracing for less water and dry lawns as drought threatens to leave a large swath of the region with a growing water shortage.
    
    In a remarkable indication of drought severity, officials in Southern California have declared a first-of-its-kind action limiting outdoor water use to one day a week for nearly 8 million residents.
    
    Much remains to be determined about how daily life will change as people adjust to a drier normal. But officials are warning that the situation is dire and could lead to even more severe limits later in the year.
    ```

    The combination of a more specific system message results in a consistent format for the results.

     ![](../media/L3T3S8-1209.png)

1. In the **Instructions (1)** box, replace the existing text with the following statement: **You are an AI assistant that helps people find information.** and select **Save (2)**.

   ![](../media/L3T3S5-1209.png)

1. Select the **New chat** icon, and then submit the following prompt:

    ```prompt
    1. Create a list of animals
    2. Create a list of whimsical names for those animals
    3. Combine them randomly into a list of 25 animal and name pairs
    ```

    The model will likely respond with an answer to satisfy the prompt, split into a numbered list. This is an appropriate response, but suppose what you wanted was for the model to write a Python program that performs the tasks you described?

    ![](../media/L3T3S9-1209.png)

1. In the **Instructions (1)** box, replace the existing text with the following statement: **You are a coding assistant helping write Python code.** and select **Save (2)**.

    ![](../media/L3T3S10-1209.png)

1. Select the **New chat** icon, and then submit the following prompt:

    ```prompt
    Write a Python function named Multiply that multiplies two numeric parameters.
    ```

1. Review the response, which should include sample Python code that meets the requirement in the prompt.

    ![](../media/L3T3S11-1209.png)

### Task 4: Set up an application in Cloud Shell

In this task, you will integrate with an Azure OpenAI model by using a short command-line application running in Cloud Shell on Azure. Open a new browser tab to work with Cloud Shell.

1. Navigate to the **[Azure portal](https://portal.azure.com?azure-portal=true)**, select the **[>_]** (*Cloud Shell*) button at the top of the page to the right of the search box. A Cloud Shell pane will open at the bottom of the portal.

    ![](../media/L3T4S1-1209.png)

    >**Note:** If you can't find Cloud Shell, click on the **ellipsis (...)** and then select **Cloud Shell** from the menu.

1. The first time you open the Cloud Shell, you may be prompted to choose the type of shell you want to use (*Bash* or *PowerShell*). Select **Bash**. If you don't see this option, skip the step.  

   ![](../media/L3T4S2-1209.png)

1. Within the **Getting started** page, select **Mount storage account (1)**, select your **Storage account subscription (2)** from the dropdown and click **Apply (3)**.

   ![](../media/L3T4S3-1209.png)

1. Within the **Mount storage account** page, select **I want to create a storage account (1)** and click **Next (2)**.

   ![](../media/L3T4S4-1209.png)

1. On the **Create storage account** page, enter the following details:

    - Subscription: Choose the **Default subscription (1)**.

    - Resource group: Select **openai-<inject key="Deployment-ID" enableCopy="false"></inject> (2)**

    - Region: **<inject key="Region" enableCopy="false"></inject> (3)**

    - Storage account name: **storage<inject key="Deployment-ID" enableCopy="false"></inject> (4)**

    - File share: Create a new file share named **none (5)**

    - Click **Create (6)**

        ![](../media/L3T4S5-1209.png "Create storage account")
        
      >**Note:** If you encounter any deployment issues related to region availability or capacity, update the region to East US 2 and retry the deployment.
   
1. Make sure the type of shell indicated on the top left of the Cloud Shell pane is switched to *Bash*. If it's *PowerShell*, switch to *Bash* by selecting **Switch to Bash**.

1. Note that you can resize the cloud shell by dragging the separator bar at the top of the pane, or by using the **&#8212;**, **&#9723;**, and **X** icons at the top right of the pane to minimize, maximize, and close the pane. For more information about using the Azure Cloud Shell, see the [Azure Cloud Shell documentation](https://docs.microsoft.com/azure/cloud-shell/overview).

1. Once the terminal starts, enter the following commands to download the sample application and save it to a folder called `mslearn-openai`.

    ```bash
   rm -r mslearn-openai -f
   git clone https://github.com/CloudLabs-MOC/mslearn-openai
    ```

1. The files are downloaded to a folder named **mslearn-openai**. Navigate to the lab files for this task using the following command.

    ```bash
    cd mslearn-openai/Labfiles/03-prompt-engineering
    ```

    ![](../media/L3T4S6-1209.png)

    >**Note:** Applications for both **C#** and **Python** have been provided, as well as text files that provide the prompts. Both apps feature the same functionality.

1. Open the built-in code editor using the following command, and observe the prompt files that you'll be using in the `prompts` folder.

    ```bash
    code .
    ```

    ![](../media/L3T4S7-1209.png)

<validation step="e23f27c4-7eec-48ce-9be7-c591acf90cc7" />

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
> - Hit the Validate button for the corresponding task. If you receive a success message, you can proceed to the next task. 
> - If not, carefully read the error message and retry the step, following the instructions in the lab guide.
> - If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help you out.

### Task 5: Configure your application

In this task, you will complete key parts of the provided C# or Python application to enable it to use your Azure OpenAI resource with asynchronous API calls, as both apps feature the same functionality.

1. In the code editor, expand the **CSharp** or **Python** folder, depending on your language preference. Each folder contains the language-specific files for an app into which you're going to integrate Azure OpenAI functionality.

1. If you're using **C#**, open the **CSharp.csproj** file, replace its contents with the following code, and then press **Ctrl+S** to save the file.

    ```
    <Project Sdk="Microsoft.NET.Sdk">

      <PropertyGroup>
        <OutputType>Exe</OutputType>
        <TargetFramework>net9.0</TargetFramework>
        <ImplicitUsings>enable</ImplicitUsings>
        <Nullable>enable</Nullable>
      </PropertyGroup>

      <ItemGroup>
        <PackageReference Include="Azure.AI.OpenAI" Version="2.1.0" />
        <PackageReference Include="Microsoft.Extensions.Configuration" Version="8.0.*" />
        <PackageReference Include="Microsoft.Extensions.Configuration.Json" Version="8.0.*" />
      </ItemGroup>

      <ItemGroup>
        <None Update="appsettings.json">
          <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
        </None>
      </ItemGroup>

    </Project>
    ```

     ![](../media/L3T5S1-1209.png)

1. Open the configuration file for your language.

    - C#: `appsettings.json`
    - Python: `.env`
    
1. In the configuration file, enter the following values for your Azure OpenAI service, and then save the file by pressing **Ctrl+S**.

    - **Endpoint**: The endpoint URL from your Azure OpenAI resource.
    - **Key**: The **KEY 1** value from your Azure OpenAI resource.
    - **Model name**: Set this to **text-turbo** (the name of your model deployment).

        > **Note:** You can get the Azure OpenAI endpoint and key values from the Foundry resource's **Keys and Endpoint** section under **Resource Management**. Refer to `Task 1: Step 6`.

        - **C#:**

            ![](../media/L3T5S2-1209.png) 

        - **Python:**
     
            ![](../media/q3.png)

1. Navigate to the folder for your preferred language and install the necessary packages.

    **C#:**

    ```bash
    cd CSharp
    dotnet add package Azure.AI.OpenAI --version 2.1.0
    ```

    >**Note:** Azure Cloud Shell includes the .NET 9 SDK, so you don't need to install .NET separately.

    **Python:**
   
    ```bash
    cd Python
    pip install python-dotenv
    pip install openai==1.56.2
    ```

    ![](../media/L2T3S9python-0205.png)

      > **Note:** If you receive a permission error after executing the installation command as shown in the above image, please run the below command for installation.
      > ```bash
      > pip install --user python-dotenv
      > pip install --user openai==1.56.2
      > ```

1. Open the code file for your language, and replace the comment **Add Azure OpenAI packages** with the code to add the Azure OpenAI SDK libraries.

    **C#:** Program.cs

    ```csharp
    // Add Azure OpenAI packages
    using Azure.AI.OpenAI;
    using OpenAI.Chat;
    using System.ClientModel;
    ```

      ![](../media/L3T5S3-1209.png)

    **Python:** prompt-engineering.py

    ```python
    # Add Azure OpenAI import
    from openai import AsyncAzureOpenAI
    ```

      ![](../media/L3T3S10p1707.png)

1. Add the necessary code for configuring the client.

    **C#:** Program.cs - Add the code in the **Initialize the Azure OpenAI client** section

    ```csharp
    // Initialize the Azure OpenAI client
    AzureOpenAIClient azureClient = new(new Uri(oaiEndpoint), new ApiKeyCredential(oaiKey));
    ChatClient chatClient = azureClient.GetChatClient(oaiModelName);
    ```

      ![](../media/L3T5S4-1209.png)

    **Python:** prompt-engineering.py - Add the code in the **Set OpenAI configuration settings** section

    ```python
    # Configure the Azure OpenAI client
    client = AsyncAzureOpenAI(
        azure_endpoint = azure_oai_endpoint, 
        api_key=azure_oai_key,  
        api_version="2024-02-15-preview"
        )
    ```

      ![](../media/L3T3S11p-1707.png)

    >**Note:** Make sure to indent the code by eliminating any extra white spaces after pasting it into the code editor.

1. In the function that calls the Azure OpenAI model, add the code to format and send the request to the model.

    **C#:** Program.cs - Replace the comments **Create chat completion options** and **Get response from Azure OpenAI** with the following code

    ```csharp
    // Create chat completion options
    ChatCompletionOptions chatCompletionOptions = new ChatCompletionOptions();

    // Get response from Azure OpenAI
    ChatCompletion completions = await chatClient.CompleteChatAsync(
    [
        new SystemChatMessage(systemPrompt),
        new UserChatMessage(userPrompt)
    ],
    chatCompletionOptions
    );
    string completion = completions.Content[0].Text;
    ```

      ![](../media/L3T5S5-1209.png)

    **Python:** prompt-engineering.py - Add the code in the **Build the messages array** section

    ```python
    # Format and send the request to the model
        messages =[
                {"role": "system", "content": system_message},
                {"role": "user", "content": user_message},
        ]

        print("\nSending request to Azure OpenAI model...\n")
    

    # Call the Azure OpenAI model
        response = await client.chat.completions.create(
        model=model,
        messages=messages
        )
    ```

      ![](../media/L3T3S12p-1707.png)

    >**Note:** Make sure to indent the code by eliminating any extra white spaces after pasting it into the code editor.

1. The modified code should look as shown below:

    **C#**
      
    ```csharp
    // Implicit using statements are included
    using System.Text;
    using System.Text.Json;
    using Microsoft.Extensions.Configuration;
    using Microsoft.Extensions.Configuration.Json;
    using Azure;

    // Add Azure OpenAI packages
    using Azure.AI.OpenAI;
    using OpenAI.Chat;
    using System.ClientModel;

    // Build a config object and retrieve user settings.
    IConfiguration config = new ConfigurationBuilder()
        .AddJsonFile("appsettings.json")
        .Build();
    string? oaiEndpoint = config["AzureOAIEndpoint"];
    string? oaiKey = config["AzureOAIKey"];
    string? oaiModelName = config["AzureOAIModelName"];

    string command;
    bool printFullResponse = false;

    do {
        Console.WriteLine("\n1: Basic prompt (no prompt engineering)\n" +
        "2: Prompt with email formatting and basic system message\n" +
        "3: Prompt with formatting and specifying content\n" +
        "4: Prompt adjusting system message to be light and use jokes\n" +
        "\"quit\" to exit the program\n\n" + 
        "Enter a number to select a prompt:");

        command = Console.ReadLine() ?? "";
        
        switch (command) {
            case "1":
                await GetResponseFromOpenAI("../prompts/basic.txt");
                break;
            case "2":
                await GetResponseFromOpenAI("../prompts/email-format.txt");
                break;
            case "3":
                await GetResponseFromOpenAI("../prompts/specify-content.txt");
                break;
            case "4":
                await GetResponseFromOpenAI("../prompts/specify-tone.txt");
                break;
            case "quit":
                Console.WriteLine("Exiting program...");
                break;
            default:
                Console.WriteLine("Invalid input. Please try again.");
                break;
        }
    } while (command != "quit");

    async Task GetResponseFromOpenAI(string fileText)  
    {   
        Console.WriteLine("\nSending prompt to Azure OpenAI endpoint...\n\n");

        if(string.IsNullOrEmpty(oaiEndpoint) || string.IsNullOrEmpty(oaiKey) || string.IsNullOrEmpty(oaiModelName) )
        {
            Console.WriteLine("Please check your appsettings.json file for missing or incorrect values.");
            return;
        }
        
        // Initialize the Azure OpenAI client
        AzureOpenAIClient azureClient = new(new Uri(oaiEndpoint), new ApiKeyCredential(oaiKey));
        ChatClient chatClient = azureClient.GetChatClient(oaiModelName);

        // Read text file into system and user prompts
        string[] prompts = System.IO.File.ReadAllLines(fileText);
        string systemPrompt = prompts[0].Split(":", 2)[1].Trim();
        string userPrompt = prompts[1].Split(":", 2)[1].Trim();

        // Write prompts to console
        Console.WriteLine("System prompt: " + systemPrompt);
        Console.WriteLine("User prompt: " + userPrompt);
        
        // Create chat completion options
        ChatCompletionOptions chatCompletionOptions = new ChatCompletionOptions();

        // Get response from Azure OpenAI
        ChatCompletion completions = await chatClient.CompleteChatAsync(
        [
            new SystemChatMessage(systemPrompt),
            new UserChatMessage(userPrompt)
        ],
        chatCompletionOptions
        );
        string completion = completions.Content[0].Text;

        // Write response full response to console, if requested
        if (printFullResponse)
        {
            Console.WriteLine($"\nFull response: {JsonSerializer.Serialize(completions, new JsonSerializerOptions { WriteIndented = true })}\n\n");
        }

        // Write response to console
        Console.WriteLine($"\nResponse: {completion}\n\n");
    }
    ```
   
    **Python**
   
    ```python
    import os
    import asyncio
    from dotenv import load_dotenv
    
    # Add OpenAI import
    # Add Azure OpenAI package
    from openai import AsyncAzureOpenAI
    
    # Set to True to print the full response from OpenAI for each call
    printFullResponse = False
    
    async def main(): 
        try: 
            # Get configuration settings 
            load_dotenv()
            azure_oai_endpoint = os.getenv("AZURE_OAI_ENDPOINT")
            azure_oai_key = os.getenv("AZURE_OAI_KEY")
            azure_oai_model = os.getenv("AZURE_OAI_MODEL")
            
            # Set OpenAI configuration settings
            # Configure the Azure OpenAI client
            client = AsyncAzureOpenAI(
                azure_endpoint = azure_oai_endpoint, 
                api_key=azure_oai_key,  
                api_version="2024-02-15-preview"
                )
        
    
            while True:
                print('1: Basic prompt (no prompt engineering)\n' +
                    '2: Prompt with email formatting and basic system message\n' +
                    '3: Prompt with formatting and specifying content\n' +
                    '4: Prompt adjusting system message to be light and use jokes\n' +
                    '\'quit\' to exit the program\n')
                command = input('Enter a number:')
                if command == '1':
                    await call_openai_model(messages="../prompts/basic.txt", model=azure_oai_model, client=client)
                elif command =='2':
                    await call_openai_model(messages="../prompts/email-format.txt", model=azure_oai_model, client=client)
                elif command =='3':
                    await call_openai_model(messages="../prompts/specify-content.txt", model=azure_oai_model, client=client)
                elif command =='4':
                    await call_openai_model(messages="../prompts/specify-tone.txt", model=azure_oai_model, client=client)
                elif command.lower() == 'quit':
                    print('Exiting program...')
                    break
                else :
                    print("Invalid input. Please try again.")
    
        except Exception as ex:
            print(ex)
    
    async def call_openai_model(messages, model, client):
        # In this sample, each file contains both the system and user messages
        # First, read them into variables, strip whitespace, then build the messages array
        with open(messages, encoding="utf8") as file:
            system_message = file.readline().split(':', 1)[1].strip()
            user_message = file.readline().split(':', 1)[1].strip()
    
        # Print the messages to the console
        print("System message: " + system_message)
        print("User message: " + user_message)
    
        # Build the messages array
        # Format and send the request to the model
        messages =[
                {"role": "system", "content": system_message},
                {"role": "user", "content": user_message},
        ]
    
        print("\nSending request to Azure OpenAI model...\n")
    
    # Call the Azure OpenAI model
        response = await client.chat.completions.create(
        model=model,
        messages=messages
        )
        
    
        if printFullResponse:
            print(response)
    
        print("Completion: \n\n" + response.choices[0].message.content + "\n")
    
    if __name__ == '__main__': 
        asyncio.run(main())
    ```

    >**Note:** Make sure to indent the code by eliminating any extra white spaces after pasting it into the code editor.

1. To save the changes made to the file, press **Ctrl+S**, or right-click on the blank space in the code editor and select **Save**.

### Task 6: Run your application

In this task, you will run your configured app to send a request to your model and observe the response. You'll notice that the only difference between the options is the content of the prompt, while all other parameters (such as token count and temperature) remain consistent across requests.

1. In the **Cloud Shell** bash terminal, navigate to the folder for your preferred language.

1. In the interactive terminal pane, ensure the folder context is the folder for your preferred language. Then, enter the following command to run the application.

    - **C#:** `dotnet run`

      > **Note:** If you receive any warning messages, you can ignore them and continue.
      
    - **Python:** `python prompt-engineering.py`

       >**Note:** If you encounter any errors after running the Python script, try upgrading the OpenAI package by running the following command: `pip install --user --upgrade openai`

       >**Note:** If you get **ImportError: cannot import name 'ChatCompletionReasoningEffort' from 'openai.types.chat'**, run the below commands once and then run the Python application again.
       
       >```
       >pip uninstall -y openai
       >rm -rf /home/odl_user/.local/lib/python3.12/site-packages/openai
       >rm -rf /home/odl_user/.local/lib/python3.12/site-packages/openai-*
       >pip install --user --no-cache-dir openai==1.56.2
       >```

       > **Tip:** You can maximize the Cloud Shell pane by using the **&#9723;** icon at the top right of the pane to see more of the console text.

1. For the first iteration, type **1** to select **Basic prompt (no prompt engineering)**, and press **Enter**.

1. The app sends the following prompts to the model:

   -  **System prompt:** `You are an AI assistant`
   -  **User prompt:** `Write an intro for a new wildlife Rescue`

        ![](../media/L3T6S1-1209.png)

1. Observe the output. The model will likely produce a good generic introduction to a wildlife rescue.

1. Next, enter **2** to select **Prompt with email formatting and basic system message** and press **Enter**.

1. This time, the app sends the following prompts:

   - **System prompt:** `You are an AI assistant helping to write emails`
   - **User prompt:** `Write a promotional email for a new wildlife rescue, including the following: - Rescue name is Contoso - It specializes in elephants - Call for donations to be given at our website`

        ![](../media/L3T6S2-1209.png)

1. Observe the output. This time, you'll likely see the format of an email with the specific animals included, as well as the call for donations.

1. Next, enter **3** to select **Prompt with formatting and specifying content** and press **Enter**.

1. The app sends the following prompts:

   - **System prompt:** `You are an AI assistant helping to write emails`
   - **User prompt:** `Write a promotional email for a new wildlife rescue, including the following: - Rescue name is Contoso - It specializes in elephants, as well as zebras and giraffes - Call for donations to be given at our website \n\n Include a list of the current animals we have at our rescue after the signature, in the form of a table. These animals include elephants, zebras, gorillas, lizards, and jackrabbits.`

        ![](../media/L3T6S3-1209.png)

1. Observe the output and see how the email has changed based on your clear instructions.

1. Next, enter **4** to select **Prompt adjusting system message to be light and use jokes** and press **Enter**.

1. The app sends the following prompts:

   - **System prompt:** `You are an AI assistant that helps write promotional emails to generate interest in a new business. Your tone is light, chit-chat oriented, and you always include at least two jokes.`
   - **User prompt:** `Write a promotional email for a new wildlife rescue, including the following: Rescue name is Contoso, it specializes in elephants, as well as zebras and giraffes, call for donations to be given at our website, include a list of the current animals we have at our rescue after the signature in the form of a table, these animals include elephants, zebras, gorillas, lizards, and jackrabbits.`

        ![](../media/L3T6S4-1209.png)

1. Observe the output. This time, you'll likely see the email in a similar format, but with a much more informal tone. You'll likely even see jokes included!

1. Enter **quit** to exit the program.

## Summary

In this lab, you explored how prompt engineering can influence the behavior of an AI model. You experimented with different agent instructions in the agent playground to see how they affected the model's responses. You also set up a simple application in Cloud Shell that interacts with your Azure OpenAI model, allowing you to see how different prompts yield different results while keeping other parameters constant.

### You have successfully completed the lab.
