# Explore content filters in Azure OpenAI

### Overall Estimated Duration: 1 hour

## Overview

This lab explores the content filters in Azure OpenAI, where you'll provision a Microsoft Foundry resource, deploy a gpt-5-mini model, generate natural language output with an agent, and create a guardrail that applies content filters to the agent and model. By the end of this lab, you'll understand how content filters help prevent harmful output.

## Objective

This lab provides hands-on experience with Azure OpenAI in Microsoft Foundry, including provisioning a Microsoft Foundry resource, deploying a model, generating natural language output with an agent, and creating a guardrail. By the end of this lab, you will be able to:

- **Explore content filters in Azure OpenAI:** This hands-on exercise demonstrates how to construct and maintain content filters in Azure OpenAI to control and refine generated outputs. Participants will learn about and implement content filters in Azure OpenAI to control and refine created material.

## Pre-requisites

- **Development Skills:** Basic programming knowledge and experience with APIs and SDKs.

- **AI Concepts:** Understanding prompt engineering and responsible AI concepts such as content filtering.

- **Content Management:** Understanding content filtering techniques and harm categories.

## Architecture

The architecture leverages Azure OpenAI in Microsoft Foundry to provision resources, deploy models, generate natural language output with an agent, and apply guardrails with content filters, enabling responsible AI solutions with Azure’s scalability and security.

## Architecture Diagram

 ![](../media/lab7arc.JPG)

## Explanation of Components

The architecture for this lab involves the following key components:

- **Microsoft Foundry Resource:** Provision a Microsoft Foundry resource to access OpenAI’s advanced AI models, enabling integration with custom applications.

- **Model Deployment:** Deploy an OpenAI model to access and utilize its functionality for testing and application use cases.

- **Natural Language Output Generation:** Generate natural language output using an agent based on the deployed model.

- **Guardrails:** Create a guardrail with content filters for hate, sexual, self-harm, and violence, and assign it to the agent and model.

## Getting Started with Lab

Once the environment is provisioned, a virtual machine (JumpVM) and a lab guide will be loaded in your browser. Use this virtual machine throughout the workshop to perform the lab. You can see the number in the bottom area of the lab guide to switch to different exercises.

## Accessing Your Lab Environment

Once you're ready to dive in, your virtual machine and the **Guide** will be right at your fingertips within your web browser.

![](../media/en-a.png "Lab Environment")

## Virtual Machine & Lab Guide
 
Your virtual machine is your workhorse throughout the workshop. The lab guide is your roadmap to success.

## Lab Guide Zoom In/Zoom Out

To adjust the zoom level for the environment page, click the **A↕: 100%** icon located next to the timer in the lab environment.

![Manage Your Virtual Machine](../media/zoominout1.png)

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
    
2. You'll see the **Sign in to continue to Microsoft Azure** tab. Here, enter your credentials:
 
   - **Email/Username:** <inject key="AzureAdUserEmail"></inject>
 
       ![Enter Your Username](../media/sc900-image-1.png)
 
3. Next, provide your Temporary Access Pass:
 
   - **Temporary Access Pass:** <inject key="AzureAdUserPassword"></inject>
 
       ![](../media/pwrd1.png)
 
4. In the **Stay signed in?** pop-up, click **No**.
 
## Support Contact

The CloudLabs support team is available 24/7, 365 days a year, via email and live chat to ensure seamless assistance at any time. We offer dedicated support channels tailored specifically for both learners and instructors, ensuring that all your needs are promptly and efficiently addressed.

Learner Support Contacts:

- Email Support: cloudlabs-support@spektrasystems.com

- Live Chat Support: https://cloudlabs.ai/labs-support

Now, click on **Next** from the lower right corner to move on to the next page.

![Start Your Azure Journey](../media/nextpage1.png)

## Happy Learning!!
