---
title: "WordPress White Screen of Death: How to Fix It Step by Step"
seo_title: "WordPress White Screen of Death"
short_title: "WordPress White Screen"
description: "Facing the WordPress white screen of death? Learn how to find the cause and fix it safely using simple steps like disabling plugins and checking memory."
dek: "A blank screen can feel terrifying, but it is usually caused by a simple plugin conflict or memory limit. Here is how I troubleshoot and fix it step by step."
slug: "wordpress-white-screen-of-death"
date: 2026-12-19
updated: 2026-12-19
author: "Salman Ali Rafeeq"
category: "Web Development"
tags: ["WordPress", "Troubleshooting", "Web Development", "Maintenance"]
keywords: ["wordpress white screen of death", "fix wordpress white screen", "wordpress blank page", "white screen of death fix", "troubleshoot wordpress white screen", "wordpress fatal error screen"]
draft: false
generated_by: "gemini/gemini-flash-latest"
---

Few things feel more stressful than visiting your website and seeing nothing but an empty, blank page. The WordPress white screen of death—which often appears as a plain white screen or a message saying "There has been a critical error on this website"—instantly locks out your visitors and often blocks your access to the admin dashboard.

When this happens, your site has not vanished, and your content is rarely lost. In this guide, I will walk you through a step-by-step process to troubleshoot the WordPress white screen, find the exact error causing the shutdown, and get your site back online safely.

## What causes the WordPress white screen of death

In technical terms, a WordPress blank page is almost always caused by a PHP fatal error. WordPress runs on PHP, a server-side programming language. When a script runs into an error it cannot recover from, it stops running entirely. Instead of showing half of a broken layout, the server simply returns an empty response or a generic fatal error screen.

The most common reasons behind this sudden failure include:

- **Faulty plugin updates or conflicts:** Two plugins trying to use the same function name, or a plugin that is incompatible with your current WordPress version.
- **Theme errors:** A mistake in your theme's `functions.php` file or an unhandled bug introduced during an update.
- **Exhausted PHP memory:** Your hosting server only gives your site a specific amount of memory to run scripts. If a heavy plugin demands more memory than allowed, the script crashes.
- **Corrupted core files:** An incomplete automatic WordPress update can leave essential files missing or damaged.

Table: Common causes of the white screen of death and where they originate
| Cause | Typical Trigger | Where to Fix It |
|---|---|---|
| Plugin conflict | Updating or activating a plugin | `wp-content/plugins` folder |
| Theme crash | Custom code edits or theme update | `wp-content/themes` folder |
| Memory exhaustion | Running complex tasks or backups | `wp-config.php` file |
| PHP version mismatch | Hosting PHP upgrade | Hosting control panel |

:::callout Note
Before making any changes to your files, open your hosting control panel and take a quick snapshot or manual backup. Having an untouched copy of your current site gives you peace of mind while troubleshooting.
:::

## Step 1: Check your site recovery email or debug mode

Recent versions of WordPress include a built-in protection feature against fatal errors. When a fatal error occurs, WordPress attempts to catch it, show the "There has been a critical error on this website" screen, and send an automated email to your administration email address.

Check your inbox (and spam folder) for an email with the subject line "Your Site is Experiencing a Technical Issue". This email usually contains two critical pieces of information: the exact plugin or theme file causing the error, and a link to log in via "Recovery Mode" to turn off the broken extension. If you do not receive these notifications, you may need to [fix WordPress not sending emails](../fix-wordpress-not-sending-emails/) once the site is back up.

If no email arrives, you can force WordPress to display the hidden error directly on the screen by turning on debug mode.

### How to enable WP_DEBUG

1. Log into your hosting account and open the **File Manager** (or connect via an FTP client like FileZilla).
2. Open your website's root directory (usually named `public_html`, `www`, or your site name).
3. Find the `wp-config.php` file, right-click, and select **Edit**.
4. Scroll down toward the line that says `/* That's all, stop editing! Happy publishing. */`.
5. Look for the line `define( 'WP_DEBUG', false );` and replace it with this snippet:

```php
define( 'WP_DEBUG', true );
define( 'WP_DEBUG_LOG', true );
define( 'WP_DEBUG_DISPLAY', false );
```

This configuration tells WordPress to record all errors quietly into a file located at `wp-content/debug.log` instead of exposing sensitive server paths to your public visitors. Open that log file, look at the last few lines, and you will usually see the file path of the specific plugin or theme file causing the crash.

## Step 2: Disable all WordPress plugins

If the debug log points toward a plugin—or if you cannot check the log—disabling all your plugins is the fastest way to see if a plugin conflict is to blame. Because you likely cannot access the WordPress admin panel, you can deactivate them directly through your server files.

1. In your hosting File Manager or FTP client, navigate to the `wp-content` folder.
2. Locate the folder named `plugins`.
3. Rename this folder to something like `plugins_deactivated`.

> Renaming the plugins folder immediately forces WordPress to deactivate all active plugins because it can no longer find their files.

Now, reload your website in an incognito window. If the blank page disappears and your site loads, a plugin was definitely the culprit. 

To find out which one caused the issue, rename the folder back to `plugins`. Open your WordPress admin dashboard (which should now be accessible), go to **Plugins > Installed Plugins**, and activate your plugins one by one. Refresh your site after each activation. The moment the white screen returns, the last plugin you activated is the broken one. You can then delete that specific plugin folder and look for an alternative.

## Step 3: Switch back to a default WordPress theme

If turning off your plugins did not fix the WordPress white screen, the problem might reside in your active theme. A single missing semicolon or an incompatible function in your theme's code can bring down the entire site.

You can switch to a default theme using the same folder-renaming method:

1. In your File Manager, open `wp-content/themes`.
2. Find the folder for your currently active theme (for example, `my-custom-theme`).
3. Rename it to `my-custom-theme_disabled`.

When WordPress cannot find the active theme, it automatically falls back to one of the default WordPress themes installed on your site, such as Twenty Twenty-Four or Twenty Twenty-Three. Check your website again. If it loads properly, your theme has an internal bug or an incompatibility with your version of PHP. If you need a more reliable foundation in the future, review how to [choose a WordPress theme](../how-to-choose-a-wordpress-theme/) that follows strict coding standards.

## Step 4: Increase your PHP memory limit

Sometimes neither your plugins nor your theme are strictly broken; they are simply starved of resources. E-commerce sites running WooCommerce or sites using visual page builders require more memory than a basic blog. When WordPress runs out of allocated memory, it simply halts execution and presents a blank page.

You can raise your memory limit manually by editing your configuration file:

1. Open your `wp-config.php` file in the site root directory.
2. Add the following line just before the comment that says `/* That's all, stop editing! */`:

```php
define( 'WP_MEMORY_LIMIT', '256M' );
```

This instructs your server to allow WordPress up to 256 megabytes of memory. Save the file and refresh your website. If your hosting provider allows users to override memory limits, this single line often brings a stalled site right back to life. If it does not help, your host may enforce a hard limit on your plan, meaning you might need to check your package limits or learn how to [choose web hosting for small business](../choose-web-hosting-for-small-business/) that provides higher baseline resources.

:::callout Tip
If you recently performed updates right before the crash, always remember to [clear WordPress cache](../how-to-clear-wordpress-cache/) and your browser cache. Stale cached files can sometimes display an empty screen even after the underlying server error has been corrected.
:::

## Step 5: Restore a recent backup if nothing works

If you have stepped through plugins, themes, and memory limits without success, the fastest path to getting your business back online is restoring a clean backup.

Most modern web hosts keep automated daily backups accessible through your hosting dashboard. You can usually restore your files and database with a single click. If you manage backups yourself using a dedicated plugin, download the archive files and follow the steps in my guide on how to [back up a WordPress site](../how-to-back-up-a-wordpress-site/) to restore your files.

To avoid running into sudden downtime in the future, make it a habit to [set up a WordPress staging site](../set-up-a-wordpress-staging-site/) where you can safely test updates, and always follow the proper checklist on how to [update WordPress safely](../how-to-update-wordpress-safely/).

If you need a developer to inspect your server logs, isolate complex PHP errors, or clean up your setup, you can take a look at [my work](../../#work) or [get in touch](../../#contact) directly.

## Frequently asked questions {#faq data-toc-label="FAQ"}

### Will fixing the white screen delete my posts and pages?
No, your content is stored separately in your MySQL database, while the white screen is almost always caused by PHP script failures inside your theme or plugin files. Following the troubleshooting steps above will keep your database records intact.

### Why did my site go blank after updating a plugin?
Updates can introduce code that conflicts with your current WordPress version, your active theme, or your server's PHP version. Deactivating the newly updated plugin via FTP or File Manager will instantly restore your site.

### What should I do if I cannot find the wp-config.php file?
The `wp-config.php` file sits in the root folder of your WordPress installation, usually named `public_html` or `htdocs`. If your hosting control panel does not show it, ensure your file manager settings have "Show Hidden Files" enabled.
