---
layout: post
post_id: '082'
title: How to Clone Dataverse Records with Power Fx in Model-Driven Apps
seo_title: Clone Dataverse Records in Model-Driven Apps using Power FX
date: 2026-08-23 23:11:00 +0530
image: assets/images/082/clone-record-powerfx-featured.png
description: Clone Dataverse records in model-driven apps with Power Fx and command buttons, including related child records.
meta_keywords: Power Fx clone record, Model Driven App clone record, Dataverse clone record, Clone Account Power Fx, Clone Child Records Dataverse, Clone Records PowerFx Dynamics 365 CRM, Clone Account PowerFx Command bar
category: Dataverse
read_time: 10 mins
published: true
redirect_from:
  - /how-to-clone-dataverse-records-with- power-fx-in-model-driven-apps.html
---

If you or someone in your role has to create the same kind of records manually multiple times, you may have already hated doing it. So, I came up with something to solve this problem.

For example, if you are a salesperson who has to create orders with almost the same data every time, with only minimal changes, you still need to create a new record from scratch. You may have wished there was a **Clone** option available. So, I developed a cloning functionality using a command button and Power Fx.

I have already posted a blog on cloning a record in a Model-Driven App using a command button and JavaScript. If you want to clone a record using JavaScript, you can refer to my blog on [Clone a record in Dynamics 365 CE using JavaScript](https://tamilarasu.blog/clone-record-dynamics-365-ce-using-javascript.html).

However, there is another way to achieve this. Yes, we can use **Power Fx** instead of JavaScript to clone a record. Without much complexity, this can be done easily using Power Fx.

As a demonstration, I created a command button named **Clone Account** on the Account form. In the action, select **Run Formula** and click **Open Formula Bar**. Once the formula bar opens, use the Power Fx code below, then save and publish it.

If you want to clone a record along with its child records, you can do that as well. There is a concept called [association and disassociation of records in Dataverse](https://tamilarasu.blog/associate-disassociate-records-using-javascript-webapi-d365.html) where a parent record is related to single or multiple child records. For example, if you want to clone an order(parent) along with the same set of products(child), you can use the Power Fx code below to achieve that. 

Refer to the GIF below for a demonstration.

![Clone record using Powerfx model driven apps](assets/images/082/Screen_Recording.webp)

## References:

- [Clone records with Power Fx & custom command bar button — Jukka Niiranen blog](https://jukkaniiranen.com/2021/10/clone-records-with-power-fx-custom-command-bar-button/)
- [Customize The Command Bar In A Power Apps Model-Driven App](https://www.matthewdevaney.com/customize-the-command-bar-in-a-power-apps-model-driven-app/)
