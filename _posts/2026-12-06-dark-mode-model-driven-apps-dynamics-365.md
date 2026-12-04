---
layout: post
post_id: '004'
title: Switch to Dark Mode in Dynamics 365 CRM & Model Driven Apps
seo_title: Dark Mode in Dynamics 365 CRM and Model Driven Apps
date: 2026-12-06 23:11:00 +0530
image: /assets/images/1000139720.png
description: Learn how to enable dark mode in Dynamics 365 and Power Apps Model-Driven Apps using URL parameters, bookmarklets, and Ribbon Workbench.
meta_keywords: Dynamics 365 Dark Mode, Power Apps Dark Mode, Model-Driven Apps Dark Mode, Dynamics 365 CRM Dark Mode, Enable Dark Mode in Dynamics 365, Power Apps Model-Driven App Theme Switching, Dynamics 365 Light Mode Toggle, Power Platform Dark Mode, Model-Driven App Customization, Power Apps Theme Switching, Dynamics 365 CRM Customization, Dark Mode in Model-Driven Apps, Power Platform Model-Driven Applications, Dynamics 365 Bookmarklet
category: Dynamics 365 CE
read_time: 15 mins
published: true
redirect_from: []
---

I got to know about the recent update that allows dark/light mode switching in the Power Platform Admin Center. I have used it, and it was good. Some people want everything in dark mode. When it comes to Model-Driven Apps, they have to rely on browser extensions or other alternatives.

![Power Platform admin center dark mode](/assets/images/dark-mode-admin-center.png)

I wanted the same feature in Model-Driven Apps as well, so I searched a bit and found that we can switch to dark mode by appending the parameter `&flags=themeOption%3Ddarkmode` to the URL.

It is not as simple as just appending the parameter. There are a lot of checks that need to be done before appending it. For example, if the `flags` parameter already has some value apart from `themeOption`, we have to handle it accordingly. If the URL already has the `flags` parameter with the value `DisableFormCommandbar=true`, we have to use a comma and append the parameter without using `&flags=` again. So, if you don't want to read the full URL every time, there are two ways to enable **Dark Mode in Dynamics 365 CRM** and **Power Apps Model-Driven Apps** without relying on browser extensions. Use either of the methods below to enable and disable dark mode in Model-Driven Apps / Dynamics 365 CRM.

- Bookmarklet way
- Customization Way

#### Bookmarklet way

If you are looking for an option to use dark mode just for yourself or don’t want to add customizations to the app, you can follow this approach. This approach provides a simple way to use Dynamics 365 Dark Mode without making any Dynamics 365 CRM customizations. As dark/light mode switching is not documented, I recommend following this approach since it does not involve any customization to the app.

In this approach, we simply create a JavaScript bookmark in the browser that appends and removes the URL parameter. Find the JavaScript code below.
<script src="https://gist.github.com/tamilarasu-arunachalam/7a3e691dbd336086e34c3810c7defa58.js?file=darkModeBookmarklet.js">\</script>
To create it, open the browser’s Bookmark Manager (`Ctrl + Shift + O`), click the ellipsis (**...**) → **Add new bookmark**. Enter a name, paste the code below in the URL field, and click **Save**. For convenience, add it to the bookmarks bar.

![Dynamics 365 CRM dark mode enabled in a model-driven app](/assets/images/create-bookmarklet.png)

If you want to know more URL parameter shortcuts and try them as bookmarklets, check out my recent blog about them [here](https://tamilarasu.blog/debugging-and-troubleshooting-shortcuts-model-driven-apps.html).

#### Customization Way

This approach is not documented, and I recommend using the Bookmarklet Way if you want to use this feature. However, we can learn something new from this approach. I have a developer instance, and I wanted to try the dark/light mode feature inside the app like the one available in the Admin Center.

![Ribbon Workbench implementation for Dynamics 365 dark mode toggle](/assets/images/add-command-buttons-dark-light-mode.png)

I created two buttons in the **Application Ribbon** using **Ribbon Workbench** to implement **theme switching in a Model-Driven App**. However, we need to show the button based on the current mode. If the app is in light mode, the dark mode button should be shown, and vice versa.

![Custom dark and light mode buttons in Dynamics 365 Ribbon Workbench](/assets/images/Enable-Rule-Light-Mode.png)

![Ribbon Workbench implementation for Dynamics 365 dark mode toggle](/assets/images/Enable-Rule-Dark-Mode.png)

To hide the buttons, we have to create two enable rules, DarkMode and LightMode, these Ribbon Workbench Enable Rules help dynamically switch between Light Mode and Dark Mode in Dynamics 365 CRM. Refer to the attached images above and set the enable rules for the command.

![Ribbon Workbench implementation for Dynamics 365 dark mode toggle](/assets/images/command-Dark-Mode.png)

Finally, both commands should be configured as shown in the image above. Publish the changes. I created a new **JavaScript Web Resource** to handle **Model-Driven App theme switching** and manage the required URL parameters. As I couldn’t find icons for Dark Mode and Light Mode, I created custom SVG web resources and uploaded them. After publishing the solution and a couple of debugging sessions, it worked. Below is the code I’ve used.
<script src="https://gist.github.com/tamilarasu-arunachalam/7a3e691dbd336086e34c3810c7defa58.js?file=tx_toggleCurrentThemeMode.js">\</script>

**Note:** As this is not a documented feature, it is not recommended to use it in production environments.

![Model-Driven App theme switching using custom ribbon commands](/assets/images/dynamics-365-crm-custom-light-dark-mode.gif)

#### References:

- [Power Platform Model-driven Applications — Enable Dark Mode](https://thepowerplatformnerd.com/enable-dark-mode-in-model-driven-apps/)
- [Dark Mode in Microsoft Power Apps — Arun Potti’s Power Platform blog](https://arunpotti.com/2024/04/03/dark-mode-in-microsoft-power-apps/)
