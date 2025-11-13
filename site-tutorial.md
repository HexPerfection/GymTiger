# GymTiger Website Tutorial

Welcome to the **GymTiger Supplementation Store**! This tutorial will
guide you through the basic features and usage of the website from both
admin and user perspectives.

------------------------------------------------------------------------

## For Customers (Users)

### 1. Browsing Products

-   Navigate the homepage to view featured products.
-   Use filter options to narrow down by category, brand, goal, flavor,
    or price range.
-   Click on any product to see its detailed description, nutrition
    facts, and reviews.

### 2. Shopping Cart & Checkout

-   Click **Add to Cart** on any product page.
-   In the cart, you can:
    -   Change the quantity of items.
    -   Check the total of items added.
    -   Add more items with the sliding bar.
-   View your cart anytime by clicking the cart icon.
-   Proceed to checkout by providing shipping details and choosing a
    payment method (**Stripe** or **PayPal**).

### 3. Order Tracking

-   After purchase, users receive an email confirmation.
-   Log in and go to **My Orders** to view current and past orders with
    tracking information.

### 4. Homepage

-   Slogan of the brand and featured products menu.
-   Sliding carousel with popular products, short descriptions, and
    promo prices.

### 5. About Us & Contact Page

-   View company information, mission, and contact details.

------------------------------------------------------------------------

## For Admin Users

### 1. Admin Login

-   Access the Admin Panel via `/admin` route.
-   Log in with authorized credentials provided during setup.

### 2. Product Management

-   Add, edit, or remove products.
-   Manage product descriptions, pricing, images, inventory levels, and
    categories.

### 3. Orders & Customers

-   View incoming orders and process shipments.
-   Update order status (**Processing**, **Shipped**, **Delivered**).
-   View customer information and order history.

### 4. Promotions

-   Add promotional banners and discounts.
-   Set up coupon codes for sales campaigns.

### 5. Website Content

-   Update homepage banners and static content.
-   Maintain SEO metadata (titles, keywords, descriptions).

------------------------------------------------------------------------

## Technical Overview

  Component            Technology
  -------------------- --------------------------------------
  **Frontend**         Next.js, Tailwind CSS, Framer Motion
  **Backend**          Node.js + Express
  **Database**         PostgreSQL
  **Admin Panel**      Strapi CMS
  **Authentication**   JWT and bcrypt
  **Hosting**          AWS (EC2, S3, CloudFront)
  **Payments**         Stripe and PayPal
  **Monitoring**       Google Analytics, Sentry

------------------------------------------------------------------------

## Maintenance & Support

-   Regular monitoring is done by the **DevOps team**.
-   Bug reports and feature requests can be submitted via the **contact
    form**.
-   Site updates are deployed via **automated CI/CD pipelines**.

------------------------------------------------------------------------

Thank you for choosing **GymTiger**.\
For more assistance, reach out via the contact form on our website or
email **support@gymtiger.com**.
