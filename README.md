# Golden Wear Luxe

Create a premium, modern and extremely simple e-commerce website called Golden Wear.

1. Brand & Visual Identity

The website must feel luxurious, premium, elegant and modern, while remaining very easy to use.

Theme:

Dark luxury theme

Main background: deep black / very dark charcoal

Gold as the primary accent color

White/light gray for readable text

Subtle gold gradients and elegant glow effects

Premium typography

Clean spacing

Minimal animations

High-quality product presentation

Responsive design for mobile, tablet and desktop

The website should look like a premium fashion brand, not like a complicated online marketplace.

Use a consistent Golden Wear identity throughout the entire website.

Header:

Golden Wear logo/name

Navigation:

Brand

Offers

Fripe

Search icon / search bar

Shopping cart icon

Mobile hamburger menu

The header should remain simple and easy to navigate.

2. Website Structure

Create 3 main pages:

PAGE 1 — BRAND

This page represents Golden Wear's premium brand collection.

Include:

Large premium hero section

Golden Wear branding

Short elegant slogan

Featured products

Product categories

Product cards with:

Product image

Product name

Price

Available sizes

"Add to cart" button

"View product" button

Product details should open in a clean product page/modal with:

Large images

Product name

Price

Description

Available sizes

Quantity selector

Add to cart button

Keep the design minimal and premium.

3. PAGE 2 — OFFERS

Create a dedicated Offers page.

This page should highlight discounted products.

Include:

Large "Exclusive Offers" hero section

Discount badges

Original price crossed out

New promotional price

Product cards

Sorting/filtering options

Example filters:

All

Men

Women

Shoes

Clothes

Accessories

Make discounts visually attractive but still premium.

Avoid excessive colors. Use gold, white and subtle red only when necessary for discount information.

4. PAGE 3 — FRIPE

Create a dedicated Fripe page for second-hand / vintage clothing.

This page should be optimized for browsing a large number of products.

Include:

Search bar prominently at the top

Categories

Filters

Product grid

Filters:

Category

Size

Gender

Price

Brand

Condition

Sort by newest

Sort by price

The search experience must be extremely simple.

When the user types something such as:

"Adidas"
"pull noir"
"chaussures 43"
"veste homme"

the website should immediately show matching products.

Add:

Search suggestions

Clear search button

"No products found" message with suggestions

Fast filtering

Mobile-friendly search

The user should be able to find a product in only a few clicks.

5. PRODUCT CART

Create a clean shopping cart.

When a customer clicks "Add to cart":

Add the product to the cart

Show cart quantity

Allow changing quantity

Allow removing products

Display subtotal

Display delivery fee

Display total

The cart should be accessible from the header.

Example:

Product:
Golden Hoodie
Quantity: 1
Price: 80 DT

Delivery: 7 DT

Total: 87 DT

The delivery fee should be configurable from the backend.

6. CHECKOUT / FACTURE

When the client selects their products and clicks "Commander", create a very simple checkout page.

The client must provide:

Customer information

Full name

Phone number

Address

City

Payment method

For now, support:

Paiement à la livraison (Cash on Delivery)

Make this very clear.

The customer does NOT need to create an account.

The checkout should be extremely fast and simple.

After entering their information, show a final order summary / facture.

Example:

GOLDEN WEAR

Order #GW-XXXX

Products:

Hoodie — 80 DT

Shoes — 120 DT

Subtotal: 200 DT
Delivery: 7 DT

TOTAL: 207 DT

Customer:
Name: ...
Phone: ...
Address: ...
City: ...

Payment:
Paiement à la livraison

Then display:

"Confirmer ma commande"

7. ORDER CONFIRMATION

After the customer confirms:

Show a beautiful confirmation screen:

"Merci pour votre commande !"

"Votre commande a bien été enregistrée."

"Notre équipe vous contactera prochainement par téléphone pour confirmer votre commande."

Display:

Order number

Total amount

Customer information

Ordered products

Important:

The order should NOT be considered fully confirmed until I personally contact the customer by phone.

The website should therefore mark the order as something like:

Pending phone confirmation

8. ODOO API INTEGRATION

Prepare the website architecture for integration with Odoo through an API.

When a customer submits an order, send the following information to Odoo:

Customer:

Full name

Phone number

Address

City

Order:

Product IDs

Product names

Quantities

Product prices

Subtotal

Delivery fee

Total

Payment method

Order date

Website order number

Order status

The Odoo integration should create/save the customer and order automatically.

Order status should initially be:

Pending Phone Confirmation

I will then call the customer manually.

After I confirm the order by phone, I should be able to update the order status in Odoo.

IMPORTANT SECURITY REQUIREMENT:

Do NOT expose Odoo API credentials, database credentials, API keys or secrets in frontend code.

Use a secure backend/server-side API layer between Lovable and Odoo.

Create the integration in a modular way so that the Odoo API configuration can easily be added later.

Use environment variables for:

Odoo URL

Odoo database

Odoo API credentials

Other secrets

9. ADMIN / ORDER MANAGEMENT

Prepare the architecture so orders can be managed easily.

Possible statuses:

New Order

Pending Phone Confirmation

Confirmed

Preparing

Shipped

Delivered

Cancelled

The customer should only see a simple confirmation page.

The internal order management should contain all information necessary for me to call the customer.

10. SEARCH & USER EXPERIENCE

The website's most important principle is:

SIMPLE FOR THE CUSTOMER.

Avoid complicated interfaces.

The customer should be able to:

Open website

Browse products

Search/filter

Add products

Open cart

Enter name + phone + address

Select payment method

Confirm order

Keep the checkout process as short as possible.

No mandatory account creation.

No unnecessary popups.

No complicated menus.

11. MOBILE FIRST

The website must be extremely optimized for smartphones because most customers will probably access it from Facebook/Instagram advertisements.

Mobile design should include:

Sticky bottom/cart access where appropriate

Large buttons

Easy-to-use filters

Fast search

Large product images

Simple checkout

Very fast loading

Responsive product grid

12. PREMIUM UI DETAILS

Use subtle animations:

Product hover effects

Smooth page transitions

Elegant gold hover effects

Cart animation

Smooth search suggestions

Do NOT overdo animations.

The website should feel:
Luxury + Minimal + Fast + Trustworthy

Use rounded corners moderately, elegant cards, subtle shadows and gold borders where appropriate.

13. TECHNICAL REQUIREMENTS

Build the project with a clean and scalable architecture.

Requirements:

Responsive

SEO-friendly

Fast loading

Reusable components

Clean code

Secure API architecture

Product data should be easy to manage

Odoo integration should be modular

Environment variables for secrets

Proper error handling

Loading states

Empty states

Mobile navigation

Cart persistence

If Odoo API credentials are not yet available, create a clean mock/API service layer so the website can be developed and tested now and connected to Odoo later without rebuilding the frontend.

14. GOLDEN WEAR DESIGN DIRECTION

Overall visual inspiration:

Luxury fashion e-commerce + modern minimalism

Color direction:

Black

Dark charcoal

Metallic gold

White

Soft gray

Avoid:

Bright colorful backgrounds

Cluttered layouts

Excessive text

Complicated checkout

Too many buttons

Cheap-looking gradients

The final result should look like a real premium fashion e-commerce website, not a basic template.

Start by building the complete frontend with realistic sample products and a functional cart/checkout flow.

Then structure the backend/API layer so Odoo can be connected securely.

Make sure all three pages share the same Golden Wear design system and navigation.

This project was built with [Lovable](https://lovable.dev).

## Build with Lovable

Continue developing this project in the [Lovable editor](https://lovable.dev/projects/21469d6b-0d9c-479f-b46d-4f1c9749016d).

- **Ship faster**: describe what you want to build and Lovable handles the code.
- **Stay in sync**: every change made in Lovable is committed straight to this repository.
- **Full ownership**: this code is yours. Push to `main` on GitHub and your changes sync back into Lovable, ready for your next prompt.

## Development

Prefer working locally? You need Node.js and npm — [install with nvm](https://github.com/nvm-sh/nvm#installing-and-updating).

```sh
git clone <this-repository-url>
cd <repository-name>
npm i
npm run dev
```
