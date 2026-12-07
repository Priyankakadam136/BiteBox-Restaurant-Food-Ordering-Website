# BiteBox – Food Ordering Website

BiteBox is a multi-page food ordering website interface built with **HTML5, CSS3, and vanilla JavaScript**. Visitors can explore food items, browse categories, search the menu, add items to a shopping cart, and review an automatically calculated order summary. The project also demonstrates API-based menu management.

## Features

- Home page with popular dishes, service highlights, testimonials, and newsletter content.
- Menu catalogue with category filtering, search, and add-to-cart actions.
- Shopping cart with quantity updates, item removal, and clear-cart functionality.
- Order summary with subtotal, delivery, packaging, discount, and total calculations.
- Cart persistence through browser `localStorage` (`biteboxCart`).
- Light/dark theme preference stored in `localStorage` (`biteboxTheme`).
- Menu item create, read, update, and delete operations through MockAPI.
- About page with mission, vision, team, and restaurant information.
- Contact page with contact details, business hours, social links, and a message form.

## Technology Stack

| Technology | Usage |
|---|---|
| HTML5 | Page structure and content |
| CSS3 | Styling, layout, and responsive presentation |
| Vanilla JavaScript | Interactions, cart logic, storage, forms, and API calls |
| localStorage | Browser-side cart and theme persistence |
| MockAPI | REST-style menu item CRUD operations |
| Google Fonts | Typography |

## Project Structure

```text
BiteBox-main/
├── index.html
├── menu.html
├── cart.html
├── about.html
├── contact.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── assets/
    ├── icons/
    └── images/
```

## Getting Started

1. Download or clone this repository.
2. Open the project folder in Visual Studio Code or another code editor.
3. Open `index.html` in a browser, or run the folder with a local server such as the VS Code **Live Server** extension.
4. Navigate through the Home, Menu, Cart, About, and Contact pages.

No package installation or build step is required by the current project.

## Pages

| File | Purpose |
|---|---|
| `index.html` | Landing page and featured food content |
| `menu.html` | Food catalogue, category filtering, search, and menu management |
| `cart.html` | Shopping cart and order summary |
| `about.html` | Restaurant information, mission, vision, and team |
| `contact.html` | Contact information and message form |

## Cart Pricing Rules

The current JavaScript implements these demonstration pricing rules:

- Delivery charge: **₹40** when the cart is not empty.
- Packaging charge: **₹20** when the cart is not empty.
- Discount: **10% of subtotal** when subtotal is greater than ₹500.
- Final total: `subtotal + delivery + packaging - discount`.

These are front-end rules, not live rates from a delivery or payment provider.

## Menu API

The menu management code uses:

`https://6a86d1d070fbbd308f9857a5.mockapi.io/menu/menu`

It uses the following HTTP methods:

- `GET` – fetch menu records.
- `POST` – create a menu record.
- `PUT` – update a menu record.
- `DELETE` – delete a menu record.

Menu records contain name, price, category, rating, reviews, and image fields. API-backed features require an internet connection and availability of the configured MockAPI endpoint.

## Notes and Limitations

- This repository contains a front-end implementation; no dedicated backend or database is included.
- Cart and theme data are stored locally in the browser and are not synchronized across devices.
- Authentication, payment processing, restaurant order submission, and live delivery tracking are not implemented.
- The contact form has no configured server-side or email delivery integration.
- Google Fonts and MockAPI require internet access.
- Do not put private credentials or secrets in client-side JavaScript.

## Possible Improvements

- Add a backend and database for users, menu items, and orders.
- Implement secure authentication and role-based menu administration.
- Add checkout and payment gateway integration.
- Add order confirmation and delivery tracking.
- Improve API response validation, error handling, accessibility, and automated testing.

## Author and License

Add your name, GitHub profile, and contact details before publishing. No license file is currently included; add a `LICENSE` file if you want to define reuse and distribution permissions.
