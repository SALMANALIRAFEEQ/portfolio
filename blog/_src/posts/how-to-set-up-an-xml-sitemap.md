---
title: "How to Set Up an XML Sitemap for Your Website: A Simple Guide"
seo_title: "Set Up an XML Sitemap: Simple Guide"
short_title: "Set Up XML Sitemap"
description: "Learn how to set up an XML sitemap for your website and submit it to search engines so Google can index your pages quickly and accurately."
dek: "I show you how to generate and submit an XML sitemap on WordPress, Shopify, and Webflow so search engines find all your important pages."
slug: "how-to-set-up-an-xml-sitemap"
date: 2026-12-04
updated: 2026-12-04
author: "Salman Ali Rafeeq"
category: "SEO"
tags: ["SEO", "Google Search Console", "WordPress SEO", "Shopify SEO"]
keywords: ["set up an XML sitemap", "how to create an XML sitemap", "submit sitemap to google", "wordpress xml sitemap", "shopify sitemap setup"]
draft: false
generated_by: "gemini/gemini-3.5-flash"
---

When you launch a new website or publish fresh pages, you want search engine crawlers like Googlebot to discover your content without delay. If your site structure is complex or some pages lack clear links, search engines might miss important content. Learning how to set up an XML sitemap gives search engines a clean map of all your public pages, helping them crawl and index your site efficiently.

An XML sitemap acts as a clear roadmap for search engines. It lists every page on your domain that you want indexed, along with meta information like when each page was last updated. In this guide, I will walk you through how to find, build, and submit your sitemap across popular web platforms.

## What is an XML sitemap and why your site needs one

XML stands for Extensible Markup Language. Unlike an HTML sitemap designed for human visitors navigating a footer, an XML sitemap is a structured text file created specifically for search engine bots. It outlines your published URLs so crawlers do not have to guess your site structure.

Search engines discover content primarily by following links from one page to another. However, if your website is brand new, has hundreds of product pages, or uses deep category structures, crawlers can miss deeper content. Having a properly configured sitemap ensures search engines know every public page exists.

> An XML sitemap does not guarantee high rankings on its own, but it ensures search engine crawlers can find every valuable page on your website.

Setting up a sitemap is a core part of solid [technical SEO for small business](../technical-seo-for-small-business/). It helps search engine crawlers prioritize important pages, understand site updates, and crawl your domain more efficiently.

## How to find your existing XML sitemap

Before learning how to create an XML sitemap, you should check if your platform has already generated one. Modern website platforms and content management systems often build sitemaps automatically in the background.

To check if your website already has a live sitemap, open your browser and type your domain followed by common sitemap URL paths:

- `yourdomain.com/sitemap.xml`
- `yourdomain.com/sitemap_index.xml`
- `yourdomain.com/wp-sitemap.xml`

If one of those addresses loads an XML document listing your website pages, your site already has an active sitemap. You can also check your site's `robots.txt` file by visiting `yourdomain.com/robots.txt`. Platforms frequently list the sitemap path directly inside that file for web crawlers to read.

If those addresses return a 404 error page, you will need to generate a sitemap using your platform's settings or a plugin.

## How to set up an XML sitemap on WordPress

Since WordPress version 5.5, the platform includes a basic built-in sitemap at `yourdomain.com/wp-sitemap.xml`. While this default feature works fine for basic blogs, most site owners prefer a dedicated SEO plugin to control which pages, categories, or post types are included.

To build and manage a flexible WordPress XML sitemap, you can use popular plugins available on [WordPress.org](https://wordpress.org/). Plugins like Yoast SEO, Rank Math, or All in One SEO give you precise control over your indexable URLs.

Here is how to configure your sitemap using an SEO plugin on WordPress:

1. Log into your WordPress dashboard and go to **Plugins > Add New**.
2. Search for an SEO plugin like Yoast SEO or Rank Math, then click **Install Now** and **Activate**.
3. Open the plugin's settings menu (for example, **Yoast SEO > Settings > Site Features**).
4. Locate the **XML sitemaps** toggle and make sure it is turned on.
5. Click the preview link or visit `yourdomain.com/sitemap_index.xml` to verify the generated file.

:::callout Key takeaway
Always exclude utility pages from your sitemap. Pages like thank-you redirects, checkout pages, draft archives, and internal search results do not belong in search engine indexes.
:::

If you run an e-commerce store built on WordPress, check out my detailed [WooCommerce SEO guide](../woocommerce-seo-guide/) to ensure your product categories and tags are properly structured inside your sitemap.

## How to set up an XML sitemap on Shopify and Webflow

Hosted web platforms handle sitemaps differently than open-source platforms like WordPress. They manage sitemap files automatically on their servers so you do not need to edit code files or install third-party applications.

If you run an online store on [Shopify](https://www.shopify.com/), your store automatically builds a sitemap file at `yourdomain.com/sitemap.xml`. Shopify breaks this file into separate sitemaps for products, collections, blog posts, and static pages. Because Shopify sitemap setup is fully automated, you only need to verify the link and submit it to search engines. You can read more store optimization tips in my [Shopify SEO checklist](../shopify-seo-checklist/).

For Webflow sites, automatic sitemap generation can be enabled directly within site settings:

1. Open your project dashboard in Webflow and click **Site Settings**.
2. Select the **SEO** tab from the top menu.
3. Scroll down to the **XML Sitemap** section.
4. Toggle **Auto-generate sitemap** to **Yes**.
5. Save your changes and publish your site.

For more configuration tips on Webflow projects, see my guide to [Webflow SEO](../webflow-seo-guide/).

Table: Sitemap Features Across Popular Web Platforms
| Platform | Default Sitemap Location | Customization Method | Plugin or App Needed? |
|---|---|---|---|
| WordPress | `/wp-sitemap.xml` | SEO plugins (Yoast, Rank Math) | Recommended for full control |
| Shopify | `/sitemap.xml` | Platform automatic handling | No |
| Webflow | `/sitemap.xml` | SEO tab in Site Settings | No |

## How to submit your XML sitemap to Google Search Console

Once your sitemap file is active on your site, you should submit your sitemap to Google so Googlebot can process your content faster. Google uses the file to discover new URLs and monitor updates to existing pages.

You will manage this process inside Google Search Console. If you have not verified your site ownership yet, follow my step-by-step guide on [how to set up Google Search Console](../how-to-set-up-google-search-console/).

Follow these steps to submit your file:

1. Log into your Google Search Console account and select your website property.
2. Click on **Sitemaps** in the left navigation sidebar under the *Indexing* header.
3. Locate the **Add a new sitemap** text box.
4. Enter the relative URL path of your sitemap index (for example, `sitemap_index.xml` or `sitemap.xml`).
5. Click **Submit**.

```text
Example sitemap submission entry:
https://www.yourdomain.com/ sitemap_index.xml
```

After submitting, Google Search Console will process the file. You will see a status message showing "Success" once Google reads the file without errors.

## Common XML sitemap errors and how to fix them

Even when a sitemap file exists, technical misconfigurations can prevent search engine crawlers from reading your site properly. In my daily development work, I frequently run into a few common issues across client websites:

- **Broken links (404 errors):** Including deleted pages or broken links in your sitemap wastes crawling resources. Check your site periodically and follow my guide on [how to fix a broken link](../how-to-fix-a-broken-link/) if bad URLs surface.
- **Redirected URLs (301 or 302 redirects):** Sitemaps should only contain canonical, final destination URLs that respond with an HTTP status code of 200. Learn [how to redirect URLs properly](../how-to-redirect-urls-properly/) so your sitemap only lists clean, final destinations.
- **Blocked by robots.txt:** If your `robots.txt` file disallows search engine access to your sitemap URL or the page folders inside it, search engine crawlers will ignore the file.
- **Including "noindex" pages:** If a page contains a `noindex` tag in its header, remove it from your XML sitemap. Listing a noindexed page creates conflicting instructions for search engine bots.
- **Exceeding file size limits:** An individual XML sitemap cannot contain more than 50,000 URLs or exceed 50 MB uncompressed. If your website exceeds these limits, break your links into multiple sitemap files using a sitemap index file.

Getting your sitemap created and submitted takes just a few minutes, but it provides lasting technical benefits for search engine visibility. If you want help reviewing your website's technical SEO, feel free to explore my web development [work](../../#work) or [reach out directly](../../#contact).

## Frequently asked questions {#faq data-toc-label="FAQ"}

### Does every website need an XML sitemap?
Small websites with only a few pages connected by clear navigation links can often be indexed without one. However, having a sitemap is always recommended because it speeds up content discovery and helps search engines understand page update frequency.

### How long does it take for Google to index pages after submitting a sitemap?
Submitting a sitemap notifies Google that new content is available, but indexing times vary. Depending on site authority and crawl demand, Google might index your URLs within a few hours or take up to several weeks.

### Should I include images and media files in my main XML sitemap?
Most standard XML sitemaps focus primarily on web page URLs. However, if your website relies heavily on image search traffic—such as an e-commerce catalog or portfolio—you can include image tags within your sitemap or use dedicated image sitemap plugins.
