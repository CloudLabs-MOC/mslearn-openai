# Utilize prompt engineering in your app

### Overall Estimated Duration: 60 minutes

## Overview

This lab shows you how prompt engineering shapes the responses of Azure OpenAI models in Microsoft Foundry. You will provision a Microsoft Foundry resource, deploy a gpt-5-mini model, experiment with agent instructions and prompts in the agent playground, and then configure and run a sample application in Azure Cloud Shell that sends different prompts to your deployment.

## Objective

This lab provides hands-on experience with prompt engineering in Azure OpenAI. By the end of this lab, you will be able to:

- **Utilize prompt engineering in your app:** Provision a Microsoft Foundry resource, deploy a gpt-5-mini model, compare responses in the agent playground as you change instructions and prompts, and run a C# or Python application in Cloud Shell that uses different system and user prompts to control the format, content, and tone of the model's output.

## Pre-requisites

Participants should have basic knowledge and understanding of the following:

- **Development Skills:** Basic programming knowledge in C# or Python, and experience working with APIs and SDKs.

- **Azure Portal:** Navigating the Azure portal and working with resources and resource groups.

- **Generative AI Concepts:** A basic understanding of prompts, including system messages and user messages.

## Architecture

The architecture uses Azure OpenAI in Microsoft Foundry together with Azure Cloud Shell. You create a Microsoft Foundry resource in an existing resource group, deploy a gpt-5-mini model to it, and save the deployment as an agent to test prompts in the agent playground. You then clone a sample application in Cloud Shell, configure it with the resource's endpoint, key, and deployment name, and run it to send prompts to the model through the Azure OpenAI SDK.

## Architecture Diagram

![](../media/lab3arc.JPG)

## Explanation of Components

The architecture for this lab involves the following key components:

- **Microsoft Foundry Resource:** The Azure resource that gives you access to Azure OpenAI models, along with the endpoint and keys your application uses to call them.

- **Model Deployment:** A gpt-5-mini deployment named **text-turbo** that the agent and your application send their requests to.

- **Agent Playground:** The Microsoft Foundry playground where you change the agent's instructions and compare how the model responds to the same prompts.

- **Azure Cloud Shell:** A browser-based shell with a built-in code editor, where you clone, configure, and run the sample application.

- **Sample Application:** A C# or Python console application that sends prompt files with different system and user messages to the deployed model and displays its responses.

## Getting Started with Lab

Welcome to your Utilize prompt engineering in your app workshop! We've prepared a seamless environment for you to explore and learn about Azure services. Let's begin by making the most of this experience.

## Accessing Your Lab Environment

Once you're ready to dive in, your virtual machine and the **Guide** will be right at your fingertips within your web browser.

![](../media/img-01-14.png "Lab Environment")

## Virtual Machine & Lab Guide

Your virtual machine is your workhorse throughout the workshop. The lab guide is your roadmap to success.

## Lab Guide Zoom In/Zoom Out

To adjust the zoom level for the environment page, click the **A↕ : 100%** icon located next to the timer in the lab environment.

![Manage Your Virtual Machine](../media/img-01-15.png)

## Exploring Your Lab Resources

To get a better understanding of your lab resources and credentials, navigate to the **Environment** tab.

![](../media/env-0707.png)

## Utilizing the Split Window Feature

For your convenience, you can open the lab guide in a separate window by selecting the **Split Window** button from the top right corner.

![](../media/split-0707.png)

## Managing Your Virtual Machine

Feel free to **Start, Restart, or Stop (2)** your virtual machine as needed from the **Resources (1)** tab. Your experience is in your hands!

![Manage Your Virtual Machine](../media/RT1.png)

## Let's Get Started with Azure Portal

1. On your virtual machine, click on the **Azure Portal** icon as shown below:

   ![Launch Azure Portal](../media/sc900-image(1).png)

1. You'll see the **Sign in to continue to Microsoft Azure** tab. Here, enter your credentials:

   - **Email/Username:** <inject key="AzureAdUserEmail"></inject>

     ![Enter Your Username](../media/sc900-image-1.png)

1. Next, provide your Temporary Access Pass:

   - **Temporary Access Pass:** <inject key="AzureAdUserPassword"></inject>

     ![](../media/pwrd1.png)

1. In the **Stay signed in?** pop-up, click **Yes**.

   ![](../media/stay-signed-0707.png)

## Support Contact

The CloudLabs support team is available 24/7, 365 days a year, via email and live chat to ensure seamless assistance at any time. We offer dedicated support channels tailored specifically for both learners and instructors, ensuring that all your needs are promptly and efficiently addressed.

Learner Support Contacts:

- Email Support: cloudlabs-support@spektrasystems.com

- Live Chat Support: https://cloudlabs.ai/labs-support

Now, click on **Next** from the lower right corner to move on to the next page.

![Start Your Azure Journey](../media/nextpage1.png)

## Happy Learning!!
