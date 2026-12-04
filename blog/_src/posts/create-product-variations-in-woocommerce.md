---
title: "How to Create Product Variations in WooCommerce: A Practical Guide"
seo_title: "Create Product Variations in WooCommerce"
short_title: "Product Variations"
description: "Learn how to create product variations in WooCommerce step‑by‑step, so you can sell different sizes, colours, and options without extra plugins."
dek: "I’ll walk you through setting up variations so your customers can pick the right option every time, all from the WooCommerce dashboard."
slug: "create-product-variations-in-woocommerce"
date: 2026-12-03
updated: 2026-12-03
author: "Salman Ali Rafeeq"
category: "Web Development"
tags: ["WooCommerce", "Product Variations", "E-commerce", "Web Development"]
keywords: ["create product variations in WooCommerce", "WooCommerce variations", "product options", "size colour variations", "WooCommerce product variations", "add product variations"]
draft: false
generated_by: "groq/openai/gpt-oss-20b"
---

If you’re running a WooCommerce store and you sell the same product in different sizes or colours, you’ll quickly run into the same product page cluttered with manual entries.  
The solution? Learn how to create product variations in WooCommerce so that each option appears cleanly in the same page. This guide walks you through the whole process, from setting up attributes to testing before you go live.

You’ll discover:  

- How variations improve the user experience  
- What to prepare before you add them  
- Step‑by‑step instructions to add attributes and variations  
- How to test and publish without breaking the store  
- Answers to the most common questions

---

## Why Use Product Variations

When a customer clicks “Add to cart,” they expect to see all the options they can choose from.  
With product variations you can:  

- **Keep a single product page** – no need for dozens of similar pages.  
- **Control inventory per option** – stock levels can be set for each size or colour.  
- **Simplify pricing** – you can set different prices for each variation.  

If you skip variations and instead create a separate product for every option, you’ll end up with duplicate content, harder search‑engine optimisation, and a confusing admin experience.  

:::callout Tip
If you only have one or two options, a simple product with a dropdown might be enough, but for three or more, variations are the cleaner choice.
:::

---

## Preparing Your Product for Variations

Before you add attributes, make sure the base product is ready.

1. **Add a clear product description** – this will show on all variations.  
2. **Upload a high‑quality image** – use the same image for all variations unless you have a distinct visual for each.  
3. **Set a base price** – this will be overridden by variation prices if you set them.  

If you’re unsure whether a product should use variations, check the number of options.  
Three or more options usually justify a variation setup.  

---

## Adding a Variation Attribute

Attributes are the building blocks of variations.  
They define what customers can choose – size, colour, material, etc.

### 1. Create the Attribute

1. Go to **Products → Attributes**.  
2. Enter a name, e.g. “Colour”.  
3. Choose a slug (automatically generated).  
4. Tick “Enable archives” if you want the attribute to have its own page.  
5. Click **Add attribute**.

### 2. Add Terms to the Attribute

1. Click the “Configure terms” link next to your new attribute.  
2. Add each option (e.g. Red, Blue, Green).  
3. Save each term.  

You can also set a taxonomy slug for each term, but the default is fine for most stores.

> A single product can have multiple attributes – e.g. “Colour” and “Size”.

---

## Creating Variations in WooCommerce

Now you’ll link the attribute to the product and create the individual variations.

1. Edit the product you want to add variations to.  
2. In the **Product data** panel, change the product type to **Variable product**.  
3. Click the **Attributes** tab.  
4. Select the attribute you created (e.g. Colour) from the dropdown, then click **Add**.  
5. In the list that appears, tick “Used for variations” and add all terms.  
6. Save attributes.

### Generating Variations

1. Go to the **Variations** tab.  
2. Click **Add variation**.  
3. A new row will appear for each combination of attributes.  
4. For each variation, set:
   - **Regular price** (or sale price)
   - **SKU** (optional but helpful)
   - **Stock status** (in stock/out of stock)
   - **Weight** (if different)
   - **Image** (optional – use a specific image for a colour)

5. Click **Save changes**.  

WooCommerce will create a separate product ID for each variation, but they all share the same product page.

### Quick Reference Table

| Step | Action | Result |
|---|---|---|
| 1 | Add attribute | “Colour” appears in product editor |
| 2 | Configure terms | Red, Blue, Green are ready |
| 3 | Set product type to variable | Product can hold variations |
| 4 | Add attribute to product | Attribute shows as a dropdown |
| 5 | Generate variations | Each combination appears in list |
| 6 | Set prices & stock | Each variation is independent |

---

## Testing and Publishing

Before you let customers see the new product page, test it thoroughly.

1. **Preview the product** – check that the dropdowns show correct options.  
2. **Add each variation to the cart** – confirm the correct price and SKU appear in the cart.  
3. **Check inventory** – if a variation is out of stock, it should be hidden or show “Sold out”.  
4. **Inspect the URL** – variations share the same URL, which is good for SEO.  

If everything looks good, click **Publish**.  

:::callout Note
If you have many variations, consider using the “Bulk edit” option in the Variations tab to set prices or stock levels in one go.
:::

---

## Frequently asked questions {#faq data-toc-label="FAQ"}

### How many attributes can a product have?

You can add as many as you need, but keep the user experience in mind. Three to five attributes are usually manageable.

### Can I change a product from simple to variable later?

Yes, switch the product type to variable, add the necessary attributes, and then generate variations. Existing orders will still reference the original product ID.

### Will variations affect SEO?

No, all variations share the same product page URL, which keeps the page’s SEO value intact. Just ensure the page title and description are clear and include the main keyword.

---

If you want to see how variations work in practice, check out my other WooCommerce posts – for example, [How to Add Products in WooCommerce](../how-to-add-products-in-woocommerce/).  
You can also explore my portfolio at [../../#work](../../#work) or get in touch at [../../#contact](../../#contact).
