---
title: "Website Launch Checklist: 10 Steps Before Going Live"
seo_title: "Website Launch Checklist | Going Live"
short_title: "Website Launch Checklist"
description: "Follow this practical website launch checklist to test forms, mobile layouts, SEO tags, and security before taking your business site live."
dek: "A practical pre-launch guide I use to test forms, mobile design, SEO tags, and site security before pushing any client website live."
slug: "website-launch-checklist"
date: 2026-12-05
updated: 2026-12-05
author: "Salman Ali Rafeeq"
category: "Web Development"
tags: ["Web Development", "Checklist", "WordPress", "Webflow"]
keywords: ["website launch checklist", "pre launch website checklist", "new website launch checklist", "website go live checklist", "small business website launch"]
draft: false
generated_by: "gemini/gemini-flash-latest"
---

Launching a new website is an exciting milestone, but rushing to push the button without a website launch checklist often leads to embarrassing surprises. A broken contact form, a missing shipping setting, or a forgotten placeholder sentence can quickly turn a proud launch day into a stressful scramble. 

Whether you are launching your first online shop or updating a corporate site, running through a structured pre launch website checklist gives you confidence that everything works the way your visitors expect. Here is the step-by-step new website launch checklist I use before taking any client site live.

## Review all content, images, and page links

The first phase of any website go live checklist is a thorough review of everything your visitors will read and see. It is easy to overlook placeholder copy like "Lorem ipsum" or draft titles when you have been staring at the layout for weeks.

Read through every key page, paying close attention to headlines, contact details, opening hours, and your footer copyright text. Check your legal pages as well, including your Privacy Policy and Terms of Service, making sure placeholder company names have been replaced with your actual business details.

Next, inspect your media. Large, uncompressed images slow down your pages significantly. Make sure you compress your images and [optimize images for the web](../how-to-optimize-images-for-web/) before publishing. At the same time, ensure your key graphics have descriptive text by following good practices on [how to write alt text for images](../how-to-write-alt-text-for-images/), which helps both visually impaired visitors and search engines.

Finally, click every link in your main navigation, submenus, and footer. If you are replacing an older website, make sure that old URLs properly point to the new equivalents. Learning [how to redirect URLs properly](../how-to-redirect-urls-properly/) prevents visitors from encountering empty screens, and knowing [how to fix a broken link](../how-to-fix-a-broken-link/) will help you clean up any rogue 404 errors before public traffic arrives.

## Test every form, payment gateway, and notification

Never assume an inquiry form works just because it looks complete on the screen. A broken form means lost leads, and an untested checkout means lost revenue.

Submit an actual message through every contact form, newsletter signup box, and quote request form on your site. Confirm that the success message displays properly and check the recipient inbox to make sure the email actually arrives. On WordPress sites, transactional emails often fail silently unless properly configured; if you run into delivery issues, check my guide on [how to fix WordPress not sending emails](../fix-wordpress-not-sending-emails/). If you are using Webflow, follow best practices on [how to set up Webflow forms](../how-to-set-up-webflow-forms/) to avoid missing submissions.

If you are running an online store on WooCommerce or Shopify, run realistic test transactions. Place an order using a test card or a full discount coupon to test your entire checkout funnel.

Table: Core functional checks before opening your store
| Area to Test | What to Look For | What to Verify |
|---|---|---|
| Contact forms | Submission confirmation message | Email delivery in your inbox |
| Checkout flow | Payment gateway processing | Order created in dashboard |
| Tax & shipping | Calculations based on address | Accurate totals on final review |
| Notification emails | Automated emails to customer and admin | Clean formatting and correct links |

Ensure your payment processor is connected properly. If you use WooCommerce, review how to [set up WooCommerce payment gateways](../set-up-woocommerce-payment-gateways/) properly. For shipping rules, confirm that rates calculate correctly for different locations by reviewing your [WooCommerce shipping setup](../woocommerce-shipping-setup/) or your guide to [set up Shopify shipping](../how-to-set-up-shopify-shipping/).

:::callout Watch out
Remember to switch payment gateways from "Test" or "Sandbox" mode to "Live" mode right before you invite real customers to buy. Leaving a store in test mode prevents real cards from processing.
:::

## Check mobile layout and browser compatibility

Most visitors will browse your site from phones and tablets, so testing on desktop monitors alone is never enough for a small business website launch.

Open your site on an actual smartphone and tablet, not just a resized browser window on your computer. Tap menus, expand accordions, and test popups to make sure they can be closed easily on small screens. Ensure that phone numbers and email addresses are clickable links so mobile users can reach you with a single tap.

> A design that looks stunning on a large desktop monitor can easily become frustrating to use if buttons overlap on a mobile screen.

Test your site across the major modern web browsers:
- Google Chrome
- Apple Safari (both iOS and macOS)
- Mozilla Firefox
- Microsoft Edge

Look for alignment bugs, overlapping text, fonts that fail to load, or buttons that get pushed off the screen on smaller displays.

## Verify basic SEO settings and search indexing

Even the best-looking site will struggle to attract business if search engines cannot find or read it. Basic technical setup takes only a few minutes but prevents serious indexing issues.

Start by checking your indexing settings. In WordPress, go to **Settings > Reading** and verify that the box labeled "Discourage search engines from indexing this site" is unchecked. It is common to check this box during development, but leaving it checked after launch stops Google from showing your site in search results.

Next, confirm that every important page has a unique title tag and a compelling description. Reviewing [how to write a meta description](../how-to-write-a-meta-description/) and walking through an [on-page SEO checklist](../on-page-seo-checklist/) will help you set up click-worthy listings from day one.

Finally, confirm your XML sitemap is active. You can review [how to set up an XML sitemap](../how-to-set-up-an-xml-sitemap/) to generate your page index, and then follow the steps on [how to set up Google Search Console](../how-to-set-up-google-search-console/) so you can submit that sitemap directly to Google.

## Set up analytics, speed caching, and security basics

Once your site goes live, you need to know where your visitors come from and how quickly your pages load for them.

Set up your measurement tools before launch so you do not miss your initial traffic spikes. Learning [how to set up Google Analytics 4](../how-to-set-up-google-analytics-4/) allows you to track visitor volume, traffic sources, and conversion actions right from day one.

Next, address site speed. Fast-loading pages keep visitors engaged and improve search rankings:
1. Turn on server-level or plugin caching.
2. Enable script minification to shrink code files.
3. Test key pages using a speed testing tool like PageSpeed Insights to spot obvious bottlenecks.

If you are on WordPress, follow my guide on [how to speed up a WordPress site](../how-to-speed-up-a-wordpress-site/). If your store is built on Shopify, check the recommendations on [how to speed up Shopify](../how-to-speed-up-shopify/).

For security, ensure an SSL certificate is active on your host so visitors see `https://` and a secure padlock in their address bar. For WordPress installations, follow fundamental steps on [how to secure a WordPress site](../how-to-secure-a-wordpress-site/) by limiting login attempts, updating passwords, and configuring basic firewall rules.

## Create a clean backup and switch your domain live

The final step of your website go live checklist is pointing your custom domain name to the new website and preserving a clean starting point.

Before touching DNS records or pushing changes from a staging site to production, take a full, manual backup of your files and database. Following a guide on [how to back up a WordPress site](../how-to-back-up-a-wordpress-site/) ensures that if an unexpected error occurs during migration, you can restore everything back to working order within minutes.

:::callout Tip
Lower the TTL (Time to Live) on your domain DNS records to 300 seconds (5 minutes) about a day before launch. This helps DNS changes take effect much faster when you update your records on launch day.
:::

Once your backup is safely downloaded, update your domain records (usually the A record and CNAME) at your domain registrar to point to your new web server. Allow time for DNS changes to spread across the internet. Once the live domain opens your new website, walk through your homepage, contact form, and checkout one last time to confirm everything functions under the live domain.

If you need a developer to handle migrations, speed tuning, or build custom functionality for your business, feel free to explore [my work](../../#work) or [contact me](../../#contact) directly.

## Frequently asked questions {#faq data-toc-label="FAQ"}

### How long does a thorough website pre-launch check take?
For a standard five-to-ten-page business website, a careful pre-launch review takes between two and four hours. E-commerce sites with dozens of products and complex shipping rules often take a full day to test properly.

### What is the most common mistake made during a website launch?
The most common mistake is forgetting to uncheck the search engine visibility block in WordPress settings, which stops Google from indexing the site. Another frequent oversight is leaving payment gateways or contact forms in testing mode without verifying real notifications.

### When is the best time of week to launch a new website?
The best time is Tuesday or Wednesday morning during normal business hours. Avoid launching late on a Friday afternoon or right before a holiday weekend so that your team or developer is available if unexpected technical issues arise.
