---
title: "How to Set Up Shopify Payment Gateways: A Simple Guide"
seo_title: "Set Up Shopify Payment Gateways"
short_title: "Shopify Payment Gateways"
description: "Learn how to set up Shopify payment gateways to accept credit cards, PayPal, and local payment methods safely on your online store."
dek: "A step-by-step guide to choosing and configuring the right payment gateways for your Shopify store without technical confusion."
slug: "set-up-shopify-payment-gateways"
date: 2026-12-06
updated: 2026-12-06
author: "Salman Ali Rafeeq"
category: "E-commerce"
tags: ["Shopify", "E-commerce", "Payment Gateways", "Online Store"]
keywords: ["set up shopify payment gateways", "shopify payment methods", "shopify payments setup", "accept payments on shopify", "shopify checkout setup"]
draft: false
generated_by: "gemini/gemini-3.5-flash"
---

When you launch an online store, your main goal is to convert visitors into paying customers. If your checkout process is confusing or missing the customer's preferred payment options, buyers will abandon their carts. Learning how to **set up shopify payment gateways** correctly ensures your customers can pay smoothly while keeping your transaction costs predictable.

In this guide, I will walk you through setting up built-in Shopify payment methods, connecting third-party gateways like PayPal, adding manual methods like Cash on Delivery, and placing test orders before going live.

## Why Choosing the Right Payment Gateway Matters

A payment gateway is the software service that processes credit cards and digital payments securely on your website. It encrypts sensitive card details and transfers funds from your customer's bank account to your business bank account.

Choosing the right payment gateway affects your online store in three main ways:

- **Conversion rates:** Customers want to use payment methods they already know and trust, such as local credit cards, Apple Pay, or PayPal.
- **Transaction fees:** Every payment provider charges a processing fee per transaction. Using third-party processors on Shopify can also trigger an extra platform fee unless you use Shopify's built-in gateway.
- **Regional availability:** Not every payment processor operates globally. A gateway that works smoothly in North America might not be supported for businesses registered in Asia or Europe.

If you are still evaluating platforms for your online store, you might want to read my comparison on [Shopify vs WooCommerce](../shopify-vs-woocommerce/) to see how their payment features compare.

## How Shopify Payments Works (and When to Use It)

Shopify Payments is Shopify’s built-in payment solution, powered behind the scenes by Stripe. When you turn on Shopify Payments, your store can accept major credit cards, debit cards, Apple Pay, and Google Pay without needing to open a separate merchant account.

The main advantage of completing your **shopify payments setup** is cost savings. When you use Shopify Payments, Shopify waives the extra transaction fee that applies when using external payment providers.

:::callout Tip
Shopify Payments is available only in selected countries. Check Shopify's official documentation to confirm if your business registration address qualifies before planning your **shopify checkout setup**.
:::

### How to Enable Shopify Payments

1. Log into your Shopify admin dashboard and click **Settings** in the bottom left corner.
2. Select **Payments** from the menu.
3. In the **Shopify Payments** box, click **Complete account setup**.
4. Fill in your business details, including your business registration type, tax identifier, personal address, and bank account information.
5. Select your primary product category and save your settings.

Once submitted, your store can immediately accept credit cards and digital wallets at checkout.

> Using built-in payment options eliminates extra platform fees and gives your customers a seamless, single-page checkout experience.

## Setting Up Third-Party Payment Providers and PayPal

If Shopify Payments is not available in your country, or if your target audience expects alternative **shopify payment methods**, you can connect third-party payment providers.

### Connecting PayPal

PayPal Express Checkout is often enabled automatically when you open a Shopify store using a PayPal email address. However, you must finish connecting your business account to claim incoming funds.

1. Go to **Settings > Payments**.
2. Look for the **PayPal** section.
3. Click **Activate PayPal Express Checkout**.
4. Log into your PayPal Business account and grant permission for Shopify to access your account.

### Connecting Other Third-Party Processors

If you need to use gateways like Authorize.net, 2Checkout, or local payment services in your region:

1. Go to **Settings > Payments**.
2. Scroll down to **Supported payment providers** or **Additional payment methods**.
3. Click **Choose third-party provider**.
4. Select your processor from the list and enter your Account Keys or API credentials (found inside your gateway provider's dashboard).
5. Click **Activate**.

Here is a quick breakdown of how common Shopify payment solutions compare:

Table: Comparison of common payment solutions on Shopify
| Payment Gateway | Best For | Shopify Extra Fee Waived? | Primary Benefit |
|---|---|---|---|
| Shopify Payments | Stores in supported countries | Yes | Zero extra platform fees and simple setup |
| PayPal Express | International buyers | No (third-party fee applies) | High buyer trust and fast wallet checkout |
| Third-Party Processors | Regions unsupported by Shopify Payments | No (extra platform fee applies) | Essential for local card processing |

## Adding Manual Payment Methods like Cash on Delivery

Not all customers prefer paying online with a card. In many regions, Cash on Delivery (COD), bank transfers, or wire transfers are standard ways to **accept payments on shopify**.

Manual payment methods do not process payments automatically during checkout. Instead, the order is created with a "Payment Pending" status, allowing you to collect funds outside of Shopify before shipping the product.

To add a manual payment option:

1. Navigate to **Settings > Payments**.
2. Scroll to the **Manual payment methods** section.
3. Click **Add manual payment method** and select an option such as **Cash on Delivery (COD)** or **Bank Deposit**.
4. Enter clear instructions for your customer (such as bank details or cash payment instructions).
5. Click **Activate**.

When an order arrives using a manual method, you process the transaction manually in your admin dashboard once the cash or bank deposit arrives. To learn more about handling order statuses, read my guide on [Shopify order management](../shopify-order-management/).

## Testing Payment Gateways Before Launching

Before opening your store to real buyers, you must verify that your checkout flow works properly. Testing helps you catch issues with payment authorisations, address validation, or cart calculations.

### Method 1: Using Shopify's Bogus Gateway

Shopify provides a built-in test gateway designed to simulate orders without processing actual credit cards.

1. Go to **Settings > Payments**.
2. If Shopify Payments is enabled, temporarily deactivate it.
3. In the third-party providers section, choose **(for testing) Bogus Gateway**.
4. Click **Activate**.
5. Add a test product to your cart, proceed to checkout, and enter `1` as the credit card number to test a successful transaction, `2` to test a declined card, or `3` to test a system error.

### Method 2: Placing a Real Test Transaction

If you want to test a live gateway like Shopify Payments or PayPal:

- Temporarily change a test product's price to a small nominal amount.
- Complete the checkout process using a real credit card or PayPal account.
- Confirm that the order appears under **Orders** in your dashboard.
- Cancel and refund the order immediately to verify that refund processing works correctly.

Testing your checkout is an essential step on any complete [website launch checklist](../website-launch-checklist/).

## Frequently asked questions {#faq data-toc-label="FAQ"}

### Can I use more than one payment gateway on Shopify?
Yes, you can use Shopify Payments alongside PayPal Express and manual payment methods like Cash on Delivery at the same time. However, you can only select one primary credit card gateway to process credit card fields directly on your checkout page.

### Why is Shopify charging me an extra transaction fee?
Shopify charges an additional transaction fee based on your store subscription plan when sales are processed through third-party gateways. This extra fee is waived if you process payments using Shopify Payments.

### What happens if a customer asks for a refund?
You can process full or partial refunds directly within your Shopify admin by opening the order and clicking Refund. The money is returned to the customer's original card or wallet account via the gateway used during the original checkout.

---

If you need help configuring your store checkout, connecting payment gateways, or building a custom e-commerce site, take a look at my recent web development [work](../../#work) or [get in touch](../../#contact) to discuss your project.
