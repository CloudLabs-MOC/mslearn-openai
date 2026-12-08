# Hands-On Lab: Get started with Azure OpenAI in Microsoft Foundry

### Estimated Duration: 60 Minutes

## Overview

Azure OpenAI in Microsoft Foundry brings the generative AI models developed by OpenAI to the Azure platform, enabling you to develop powerful AI solutions that benefit from the security, scalability, and integration of services provided by the Azure cloud platform. In this exercise, you'll learn how to get started by provisioning a Microsoft Foundry resource in the Azure portal and using the Microsoft Foundry portal to deploy and explore an OpenAI model.

## Lab Objectives
In this lab, you will complete the following tasks:

- Task 1: Provision a Microsoft Foundry resource
- Task 2: Deploy a model
- Task 3: Use the model playground
- Task 4: Explore prompts and parameters 
- Task 5: Explore code generation

## Task 1: Provision a Microsoft Foundry resource

In this task, you'll create a Microsoft Foundry resource in the Azure portal and configure settings such as the resource group, region, and default project. This resource gives you access to OpenAI's advanced language models and the Microsoft Foundry portal.

1. In the **Azure portal**, search for **Microsoft Foundry (1)** and select **Microsoft Foundry (2)** under **Services**.

   ![](./media/L1T1S1-1208.png)

1. On the **Microsoft Foundry** overview page, select **Create a Foundry resource**.

   ![](./media/L1T1S2-1208.png)

1. On the **Basics** tab of **Create a Foundry resource**, enter the following settings, leaving all other options at their defaults:
    
    - Subscription: Select the **available subscription (1)**
    
    - Resource group: **openai-<inject key="DeploymentID" enableCopy="false"></inject> (2)**
    
    - Name: **OpenAI-Lab01-<inject key="DeploymentID" enableCopy="false"></inject> (3)**

    - Region: **<inject key="Region" enableCopy="false"></inject> (4)**
  
      ![](./media/L1T1S3a-1208.png)

1. Scroll down. Leave **Application insights (1)** at its default value, enter **proj-default** as the **Default project name (2)**, and then select **Review + create (3)**.

      ![](./media/L1T1S3b-1208.png)

1. On the **Review + create** tab, once validation passes, select **Create**.

1. Wait for the deployment to complete (this takes a few minutes, as a default project is also created), and then select **Go to resource**.

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
- Hit the Validate button for the corresponding task.
- If you receive a success message, you can proceed to the next task.
- If not, carefully read the error message and retry the step, following the instructions in the lab guide.
- If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help you out.

<validation step="917cb723-2d65-4411-90f9-0150a7636494" />

## Task 2: Deploy a model

In this task, you'll deploy the gpt-5-mini model to your Microsoft Foundry resource so that you can use it in the playground and from your applications.

1. On the overview page of your Microsoft Foundry resource, select **Go to Foundry portal**. The Microsoft Foundry portal opens in a new browser tab.

    ![](./media/L1T2S1-1208.png)

    >**Note:** If you see a **Your project is set up. What would you like to do next?** pop-up, select **Skip**. If you see a **Operate has now evolved into Manage** message, select **Got it**.

1. On the **proj-default** home page, under **Use a model**, select **View deployments**.

    ![](./media/L1T2S2-1208.png)
   
1. On the **Models** page, select **Deploy (1)** and then select **Deploy a base model (2)**.

     ![](./media/L1T2S3-1208.png)

1. In the model catalog, search for **gpt-5-mini (1)** and select the **gpt-5-mini (2)** model card.

   ![](./media/L1T2S4-1208.png) 
   
1. On the **gpt-5-mini** details page, select **Deploy (1)** and then select **Custom settings (2)**.

   ![](./media/L1T2S5-1208.png)

1. In the **Deploy gpt-5-mini** pane, enter the following details:

      - Deployment name: **my-gpt-model (1)**

      - Deployment type: **Global Standard (2)**

      - Tokens per Minute Rate Limit: **15000 (3)**

      - Guardrails: **DefaultV2 (4)**

      - Select **Deploy (5)**

        ![](./media/L1T2S6-1208.png)
        
1. When the deployment completes, the **my-gpt-model** page opens on the **Playground** tab. You will use this playground in the next tasks.

    ![](./media/L1T2S7-1208.png)

    > **Note:** You can ignore the **You don't have permission to create agents in this project** banner. This lab uses the model playground, which doesn't require creating an agent.
   
    > **Note:** Azure OpenAI includes multiple models, each optimized for a different balance of capabilities and performance. In this exercise, you'll use the **gpt-5-mini** model, a lightweight reasoning model that is well suited to summarizing and generating natural language and code. For more information about the available models, see [Azure OpenAI in Microsoft Foundry Models](https://learn.microsoft.com/azure/ai-foundry/openai/concepts/models).

> **Congratulations** on completing the task! Now, it's time to validate it. Here are the steps:
- Hit the Validate button for the corresponding task.
- If you receive a success message, you can proceed to the next task.
- If not, carefully read the error message and retry the step, following the instructions in the lab guide.
- If you need any assistance, please contact us at cloudlabs-support@spektrasystems.com. We are available 24/7 to help you out.

<validation step="0afa9e73-8b9e-4edf-b61b-fa953a5d5b23" />
   
## Task 3: Use the model playground

In this task, you'll use the model playground to interact with the model and test its conversational abilities.

1. In the **Playground**, verify that **my-gpt-model (1)** is selected as the **Model**. In the **Instructions (2)** box, replace the existing text with the following statement:

      ```
      You are an AI teacher that helps people learn about artificial intelligence.
      ```

      ![](./media/L1T3S1-1208.png)

      > **Note:** Instructions are applied as soon as you type them; there is no **Save** button.

1. In the chat box at the bottom right of the page, enter the text **`What is artificial intelligence?`** and press **Enter** (or select the **Send** button) to view the response.
   
      > **Note:** You may receive a response that the API deployment is not yet ready. If so, wait for a few minutes and try again.

1. Review the response, and then submit the following message to continue the conversation: **`How is it related to machine learning?`**

      ![](./media/L1T3S2-1208.png)

1. Review the response, and note that context from the previous interaction is retained (so the model understands that "it" refers to artificial intelligence).

      ![](./media/L1T3S3-1208.png)


## Task 4: Explore prompts and parameters

In this task, you'll explore prompts and parameters by experimenting with different inputs and settings to shape the AI model's responses.

1. In the **Playground** pane, select the **Parameters (1)** icon next to the model name, and set the following parameter values:
      
      - Max Completion Tokens: **500 (2)**

      - Reasoning Effort: **low (3)**

          ![](./media/L1T4S1-1208.png)

      > **Note:** gpt-5-mini is a reasoning model, so it uses **Reasoning Effort** and **Max Completion Tokens** instead of the Temperature and Max response settings used by older models. Parameter changes apply immediately.

1. Select the **New chat** icon at the top right of the chat pane, and then submit the following message:

      ```
      Write three multiple choice questions based on the following text.

      Most computer vision solutions are based on machine learning models that can be applied to visual input from cameras, videos, or images.

      - Image classification involves training a machine learning model to classify images based on their contents. For example, in a traffic monitoring solution, you might use an image classification model to classify images based on the type of vehicle they contain, such as taxis, buses, cyclists, and so on.

      - Object detection machine learning models are trained to classify individual objects within an image and identify their location with a bounding box. For example, a traffic monitoring solution might use object detection to identify the location of different classes of vehicles.

      - Semantic segmentation is an advanced machine learning technique in which individual pixels in the image are classified according to the object to which they belong. For example, a traffic monitoring solution might overlay traffic images with "mask" layers to highlight different vehicles using specific colors.
      ```

1. Review the **results**, which should consist of multiple-choice questions that a teacher could use to test students on the computer vision topics in the prompt. The total response should be smaller than the maximum completion tokens you specified as a parameter.

      ![](./media/L1T4S3-1208.png)
   
1. Observe the following about the prompt and parameters you used:

      - The prompt specifically states that the desired output should be three multiple-choice questions.
      
      - With **Reasoning Effort** set to **low**, the model spends fewer tokens reasoning and responds faster, which suits a simple task like this one.

## Task 5: Explore code generation

In this task, you'll explore code generation by testing the AI model's ability to generate code snippets based on a programming prompt.

1. In the **Instructions (1)** box, replace the existing text with the system message **`You are a Python developer.`**, and then select the **New chat (2)** icon to start a new session.

      ![](./media/L1T5S1-1208.png)

1. Submit the following user message:

      ```
      Write a Python function named Multiply that multiplies two numeric parameters.
      ```

1. Review the response, which should include sample Python code that meets the requirement in the prompt.

      ![](./media/L1T5S3-1208.png)

## Summary

In this lab, you have accomplished the following:
- Provisioned a Microsoft Foundry resource.
- Deployed the gpt-5-mini model in Microsoft Foundry.
- Used the model playground to explore instructions, parameters, and code generation.

### Conclusion
By completing this hands-on lab, you've gained practical experience with Azure OpenAI in Microsoft Foundry. You started by provisioning a Microsoft Foundry resource and deploying a gpt-5-mini model. You then explored the model playground, experimenting with instructions and reasoning parameters to shape model responses. Finally, you tested the model's ability to generate code, highlighting its potential for developer productivity.

These exercises introduced not just the mechanics of deploying and interacting with models, but also how to configure them for different use cases, whether that's conversational AI, educational Q\&A, or programming assistance. With this foundation, you're now better equipped to integrate Azure OpenAI models into real-world applications that demand scalability, flexibility, and secure access through the Azure ecosystem.

### You have successfully completed the Hands-on lab!
