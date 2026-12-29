---
layout: post
post_id: '073'
title: Auto-Approve Requests with an AI Builder Prediction Model in Power Automate
seo_title: AI Builder Prediction Model for Approvals in Power Automate
date: 2026-06-14 23:11:00 +0530
image: assets/images/073/1000118534.png
description: Use an AI Builder prediction model and Power Automate to auto-approve low-risk Dataverse requests and route the rest to managers by confidence score.
meta_keywords: Power Automate Dataverse prediction, smart approval workflow, AI-driven decision routing, predictive AI Builder model
category: Power Automate
read_time: 10 mins
published: true
redirect_from:
  - /smart-approval-system-with-prediction-model-power-automate.html
---

In this AI era, traditional approvals no longer make sense. Approvals play a major role everywhere, but they often require follow-ups and reminders to get things sorted. To address this, I planned to build a smart approval system using Dataverse, AI Builder, and Power Automate. This is a small prototype, but it can be extended to a larger solution.

The agenda is simple: when a new approval request is created, AI Builder will predict the outcome using a trained model. If the prediction likelihood is greater than 0.7, it will be auto-approved. If it is between 0.4 and 0.7, it will be sent to the manager for approval. If it is less than 0.4, it will be escalated to the senior manager.

To accomplish this, I created a Dataverse table named **ApprovalRequests** with the required fields and data types.

![ApprovalRequests table structure in Dataverse with required fields](https://cdn-images-1.medium.com/max/800/1*6XA3-7MnAYdQQwqdol9S4g.png)

Next, navigate to [https://make.powerautomate.com](https://make.powerautomate.com) and select the **AI Models** menu. From there, choose **Predict future outcomes from historical data** under the Prediction section and create a custom model. Select the table as **ApprovalRequests** and the column as **AI Decision**.

![AI Builder prediction model configuration screen in Power Automate](https://cdn-images-1.medium.com/max/800/1*csZ51WUlc0jzrFOvvw8LcQ.png)

On the next page, select the columns **Amount**, **Department**, **Priority**, and **Request Type** from the historical outcomes table.

![AI Builder prediction model configuration screen in Power Automate](https://cdn-images-1.medium.com/max/800/1*ZJK-XG0M_m_8AEChBoB1DA.png)

Train the model and publish it so that it can be used in Power Automate. Make sure the model is successfully trained and published.

Then, create an instant flow with the Dataverse trigger **“When a record is added”** for the **ApprovalRequests** table. Add the next action as AI Builder, select the trained model, and map the required inputs from the trigger outputs. When handling confidential information in approval workflows, it is important to protect sensitive data from being exposed in flow run history. Power Automate provides Secure Inputs and Secure Outputs settings to hide sensitive action data. Learn [how to protect sensitive data in Power Automate Flow using Secure Inputs and Outputs](https://tamilarasu.blog/power-automate-secure-inputs-outputs.html).

Power Automate provides retry policies to handle temporary failures when an action encounters issues such as network interruptions or service timeouts. Configuring the right retry policy helps make your approval workflows more reliable and reduces unnecessary failures. Learn [how to configure retry policies in Power Automate to handle these situations effectively](https://tamilarasu.blog/retry-policy-in-power-automate.html).

You can refer to the workflow diagram below to implement the Power Automate flow.

![Power Automate flow diagram showing AI-based approval routing logic](https://cdn-images-1.medium.com/max/800/1*vKmT70O6noC7q8zapKtDiQ.png)

Your flow will be looking like the below screenshot

![Approval flow structure](https://cdn-images-1.medium.com/max/800/1*uJUWmR3dMirV33fMxCP7WQ.png "Approval flow structure")

### Take Your Automation Further

Auto-approving requests with an AI Builder prediction model is a great way to make Power Automate workflows smarter. But reliable automation also means handling unexpected failures and keeping users informed. 

Understanding the [Retry Policy in Power Automate](https://tamilarasu.blog/retry-policy-in-power-automate.html) can help you manage temporary failures and improve flow reliability.

You can also enhance the user experience with Implement [In-App Notifications in Model-Driven Apps Using Power Automate](https://tamilarasu.blog/dynamics-365-in-app-notifications-power-automate.html), which explores how to keep users informed directly within Dynamics 365 CRM.

### References

- [Use predict action in Power Automate - AI Builder - Microsoft Learn](https://learn.microsoft.com/en-us/ai-builder/predict-action-pwr-automate)
- [A simple predictive AI Builder model in Power Automate](https://exceltown.com/en/tutorials/power-automate/a-simple-predictive-ai-builder-model-in-power-automate/)

Have a great day!
