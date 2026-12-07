---
title: "How to Clear WordPress Cache: A Step-by-Step Guide"
seo_title: "How to Clear WordPress Cache"
short_title: "Clear WordPress Cache"
description: "Learn how to clear WordPress cache across your browser, caching plugins, and hosting panel so your website edits and new design changes appear immediately."
dek: "When you edit a page or price and the old version still shows up, cache is usually why. Here is how I clear it across plugins, hosts, and browsers."
slug: "how-to-clear-wordpress-cache"
date: 2026-12-08
updated: 2026-12-08
author: "Salman Ali Rafeeq"
category: "Web Development"
tags: ["WordPress", "Web Development", "Website Maintenance"]
keywords: ["how to clear wordpress cache", "clear cache in wordpress", "wordpress cache not clearing", "clear browser cache wordpress", "wordpress caching plugin cache"]
draft: false
generated_by: "gemini/gemini-flash-latest"
---

You just updated text or swapped an image on your website, but when you reload the page, nothing changes. Learning how to clear WordPress cache is usually the fastest way to fix this issue and see your live updates immediately. Caching saves ready-made versions of your web pages so your site loads quickly, but it also means visitors might see an older snapshot instead of your latest work.

In this guide, I will walk you through each layer of caching—from your web browser down to your hosting server—so you know exactly what to clear when your updates do not show up.

## Why your WordPress site shows old content

WordPress is dynamic by default. Whenever someone visits a page, the server runs PHP code and queries your database to assemble the layout, text, and images. Because doing this for every visitor can be slow, caching tools create a static HTML copy of the completed page. Future visitors receive that saved copy instantly, which is vital for [speeding up a WordPress site](../how-to-speed-up-a-wordpress-site/).

The trouble begins when you edit a page or update a theme, but the stored copy stays in memory. Caching does not happen in just one spot; it operates in several layers between you and your website files.

Table: The common layers of website caching
| Caching Layer | Where It Lives | What It Stores |
|---|---|---|
| Browser Cache | Your computer or phone | Images, CSS stylesheets, JavaScript files |
| Plugin Cache | Inside WordPress | Pre-built HTML pages and database queries |
| Server Cache | Your hosting platform | Fast object memory and web server page copies |
| CDN Cache | Global network (e.g., Cloudflare) | Static assets and pages delivered near visitors |

When you run into an issue with your WordPress cache not clearing, it is almost always because you cleared one layer while another layer kept serving the old file.

## Step 1: Clear your browser cache first

Before you dive into WordPress settings or hosting control panels, start with your own computer. Web browsers store files locally so they do not have to download the same logo or styling file every time you visit a URL. 

To test whether the issue is local, you can force your browser to perform a "hard refresh." This tells the browser to ignore its saved local files and fetch the latest version of the page directly from the web server:

- **Windows:** Press `Ctrl + F5` or `Ctrl + Shift + R` in Chrome, Firefox, or Edge.
- **Mac:** Press `Cmd + Shift + R` in Chrome or Firefox, or `Cmd + Option + E` followed by reload in Safari.

You can also open the page in an incognito or private browsing window. Private windows do not use your existing browser cache, which makes them a quick way to verify whether the old content is only stuck on your computer. If the page still looks outdated in private mode, the old content is stored further up the chain.

:::callout Tip
If you want to clear browser cache for WordPress entirely in Google Chrome, press `Ctrl + Shift + Delete` (or `Cmd + Shift + Delete` on Mac), select "Cached images and files", set the time range to "All time", and click "Clear data".
:::

## Step 2: Clear cache inside your WordPress plugins

If the hard refresh did not solve the issue, the next place to look is your WordPress caching plugin cache. Most sites built on [WordPress](https://wordpress.org/) use a plugin to handle page caching and file minification.

Here is how to clear cache in WordPress using the most popular plugins:

### WP Rocket
Hover over the **WP Rocket** menu in the top WordPress admin toolbar and click **Clear cache**. If you only need to clear a single page, open that page in your browser while logged in, hover over WP Rocket in the top bar, and choose **Purge this cache**.

### LiteSpeed Cache
LiteSpeed places a small diamond icon in your top admin bar. Hover over the LiteSpeed icon and click **Purge All**. This immediately deletes all minified files and cached page copies.

### W3 Total Cache
Look for the **Performance** tab in your WordPress admin menu or toolbar. Hover over **Performance** and select **Purge All Caches**. You can also go to **Performance > Dashboard** and click the **empty all caches** button at the top.

### WP Super Cache
Go to **Settings > WP Super Cache** in your WordPress dashboard. Scroll down to the section labelled **Delete Cached Pages** and click the **Delete Cache** button.

### WP Fastest Cache
Click on the **WP Fastest Cache** menu in your sidebar or look for its icon in the top toolbar. Open the **Delete Cache** tab and click **Clear All Cache**.

> Always clear your plugin cache immediately after running software updates or adding custom CSS to avoid broken layouts.

Keeping your plugins working properly is an essential part of a [regular website maintenance checklist](../website-maintenance-checklist/).

## Step 3: Clear server-level cache from your hosting panel

Modern managed web hosts often handle caching directly on the web server using tools like Nginx, Varnish, or Redis. Because this happens at the server level before WordPress even runs, clearing your plugin cache might not touch these files.

When you [choose web hosting for your business](../choose-web-hosting-for-small-business/), your host usually adds a menu to your WordPress dashboard or provides a clear button in your hosting portal:

1. **Host-specific WordPress tabs:** Hosts like SiteGround, Hostinger, Kinsta, and WP Engine often place their own management tab in your WordPress dashboard. Look for an option labelled **Purge SG Cache**, **Hostinger**, or **Kinsta Cache** in the top admin bar and click the purge option.
2. **Hosting control panel:** If there is no button inside WordPress, log into your hosting account (such as cPanel or your host's custom dashboard). Find the section named **Caching**, **Speed**, or **Nginx Cache**, and click **Flush Cache**.

If you manage a live production store and frequently push large updates, consider testing them on a [WordPress staging site](../set-up-a-wordpress-staging-site/) first so you do not have to constantly purge server caches while visitors are shopping.

## Step 4: Purge your CDN cache if you use Cloudflare

A Content Delivery Network (CDN) stores static copies of your site across servers located around the world so visitors can load your pages from a data center close to them. [Cloudflare](https://www.cloudflare.com/) is one of the most widely used CDNs.

If your site routes traffic through Cloudflare, your updates might not show up until you purge its edge servers. Here is how to do that:

1. Log into your Cloudflare dashboard and click on your website domain.
2. Click on the **Caching** tab in the left-hand menu, then select **Configuration**.
3. Under the **Purge Cache** heading, click **Purge Everything**.
4. Confirm your choice. It usually takes less than 30 seconds for Cloudflare to clear its global network.

:::callout Watch out
"Purge Everything" forces Cloudflare to re-download every asset the next time someone visits your site, which can temporarily increase server load. If you only changed one image or one article, select **Custom Purge** and paste the exact URL instead.
:::

If you are actively making design changes or editing code, toggle **Development Mode** on inside Cloudflare. This temporarily bypasses the Cloudflare cache for three hours so you can see every edit in real time without manual purging.

## How to check if the cache is actually cleared

Once you have cleared your browser, plugin, host, and CDN, it is time to verify that visitors actually see the new version. If you still suspect that your WordPress cache is not clearing, try these quick checks:

1. **Test on mobile via cellular data:** Disconnect your mobile phone from your office or home Wi-Fi and open your website over your mobile network. This bypasses any local network or router caching.
2. **Add a query string to the URL:** Open your browser and add a simple query string to the end of the address, such as `yoursite.com/about/?v=1`. Query strings trick browsers and CDNs into treating the request as a brand-new page, forcing them to fetch a fresh version directly from your server.
3. **Inspect the HTTP headers:** Right-click your page, select **Inspect**, and switch to the **Network** tab. Reload the page and click on your main document URL. Look for headers like `cf-cache-status` (for Cloudflare) or `x-cache` (for server caches). A status of `EXPIRED`, `MISS`, or `BYPASS` confirms the cache was successfully refreshed.

If you run into persistent errors or broken styling after updating your site, feel free to explore [my past client work](../../#work) or [get in touch](../../#contact) so we can review your technical setup together.

## Frequently asked questions {#faq data-toc-label="FAQ"}

### Will clearing the cache slow down my WordPress site?
Yes, but only momentarily for the very next visitor who loads each page. Once that first visit rebuilds the cached copy, the page will load quickly for everyone else again.

### How often should I clear cache in WordPress?
You only need to clear your cache when you make noticeable design changes, publish updates that fail to show up, or update themes and plugins. Routine daily visits and normal blog posting usually do not require manual purging.

### Why are my edits still not showing after clearing all caches?
If your changes still do not appear, you might be editing a different template than the one active on the page, or your browser is holding onto an external stylesheet. Try checking the site in a completely different browser or testing the URL with a query string like `?test=1`.
