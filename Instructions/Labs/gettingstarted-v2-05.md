# Generate images with a gpt-image-1-mini model

### Overall Estimated Duration: 60 minutes

## Overview

This lab shows you how Azure OpenAI models in Microsoft Foundry can generate original images from natural language prompts. You will provision a Microsoft Foundry resource, deploy a gpt-image-1-mini model, generate images in the image playground, and then configure and run a sample Python or C# application in Azure Cloud Shell that calls the image-generation REST API and saves the generated image.

## Objective

This lab provides hands-on experience with image generation in Azure OpenAI. By the end of this lab, you will be able to:

- **Generate images with a gpt-image-1-mini model:** Provision a Microsoft Foundry resource, deploy a gpt-image-1-mini model, generate and refine images from text prompts in the playground, and run a C# or Python application in Cloud Shell that sends a prompt to the images REST API and saves the returned image as a PNG file.

## Pre-requisites

Participants should have basic knowledge and understanding of the following:

- **Development Skills:** Basic programming knowledge in C# or Python, and experience working with REST APIs.

- **Azure Portal:** Navigating the Azure portal and working with resources and resource groups.

- **Generative AI Concepts:** A basic understanding of prompts and how generative AI models respond to them.

## Architecture

The architecture uses Azure OpenAI in Microsoft Foundry together with Azure Cloud Shell. You create a Microsoft Foundry resource in an existing resource group, deploy a gpt-image-1-mini model to it, and use the image playground to generate images from prompts. You then clone a sample application in Cloud Shell, configure it with the resource's endpoint, key, and deployment name, and run it to send a prompt to the images REST API and save the generated image.

## Architecture Diagram

![](../media/Arch01.png)

## Explanation of Components

The architecture for this lab involves the following key components:

- **Microsoft Foundry Resource:** The Azure resource that gives you access to Azure OpenAI models, along with the endpoint and keys your application uses to call them.

- **Model Deployment:** A gpt-image-1-mini deployment named **gpt-image-1-mini** that the playground and your application send their image requests to.

- **Image Playground:** The Microsoft Foundry playground where you describe an image in natural language and review the image the model generates.

- **Azure Cloud Shell:** A browser-based shell with a built-in code editor, where you clone, configure, and run the sample application, and download the generated image.

- **Sample Application:** A C# or Python console application that sends your prompt to the images REST API, decodes the base64 image in the response, and saves it as a PNG file.

## Getting Started with Lab

Welcome to your Generate images with a gpt-image-1-mini model workshop! We've prepared a seamless environment for you to explore and learn about Azure services. Let's begin by making the most of this experience.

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
