# 🍔 BiteBox – Restaurant Food Ordering Website

BiteBox is a food ordering website interface designed to let visitors explore food options, browse the menu, add dishes to a shopping cart, and review their order total. The project is built with **HTML5, CSS3, and vanilla JavaScript**, with browser `localStorage` for cart/theme preferences and **MockAPI** for menu-item management.

<p align="center">
  <img src="assets/images/BiteBox-main/homepage.webp" alt="BiteBox homepage preview" width="100%">
</p>

## ✨ Features

- **Home page:** Food-focused landing page with hero banner, calls to action, and restaurant highlights.
- **Menu browsing:** View food items, search the menu, and filter items by category.
- **Shopping cart:** Add items, update quantities, remove items, and clear the cart.
- **Order summary:** Automatically calculates subtotal, delivery fee, packaging fee, discount, and final total.
- **Cart persistence:** Stores cart data in browser `localStorage` using the `biteboxCart` key.
- **Theme preference:** Saves the selected light/dark theme using the `biteboxTheme` key.
- **Menu management:** Uses MockAPI to retrieve, create, update, and delete menu records.
- **About page:** Shares restaurant information, mission, vision, and team details.
- **Contact page:** Provides contact information and a message form.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure and content of the website pages |
| CSS3 | Styling, layout, and responsive presentation |
| JavaScript (Vanilla) | Menu interactions, search/filtering, cart logic, calculations, theme handling, and API requests |
| Browser `localStorage` | Persists cart contents and theme preference in the browser |
| MockAPI | External REST-style API for menu-item data and CRUD operations |
| Google Fonts | Website typography |

## 📁 Project Structure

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
    ├── images/
    └── BiteBox-main/
        └── homepage.webp
```

## 🚀 Run Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Priyankakadam136/BiteBox-Restaurant-Food-Ordering-Website.git
   ```

2. Open the project folder in Visual Studio Code.
3. Open `index.html` in your browser, or use the **Live Server** extension in VS Code.
4. Navigate through the Home, Menu, Cart, About, and Contact pages.

This is a front-end project and does not require a package installation or build command. An internet connection is needed for Google Fonts and the MockAPI-powered menu features.

## 🧾 Pages

| Page | File | Description |
|---|---|---|
| Home | `index.html` | Landing page, featured content, and navigation to the menu |
| Menu | `menu.html` | Menu catalogue, category filtering, search, and API menu management |
| Cart | `cart.html` | Selected items, quantity controls, and order summary |
| About | `about.html` | Restaurant story, mission, vision, and team information |
| Contact | `contact.html` | Contact details and message form |

## 🛒 Cart Calculation

The current implementation in `js/script.js` applies these sample pricing rules:

- **Subtotal:** Sum of each item's price multiplied by its quantity.
- **Delivery charge:** ₹40 when the subtotal is greater than zero.
- **Packaging charge:** ₹20 when the subtotal is greater than zero.
- **Discount:** 10% of the subtotal when the subtotal is greater than ₹500.
- **Final total:** Subtotal + delivery charge + packaging charge − discount.

These are demonstration rules defined in the front-end code; they are not live delivery or payment-provider rates.

## 🔌 MockAPI Integration

The menu management functionality uses this endpoint:

```text
https://6a86d1d070fbbd308f9857a5.mockapi.io/menu/menu
```

The JavaScript uses the following HTTP methods:

- `GET` – fetch menu records.
- `POST` – add a menu record.
- `PUT` – update an existing menu record.
- `DELETE` – remove a menu record.

Menu records include fields such as name, price, category, rating, reviews, and image. These API features depend on the external MockAPI service being available.

## ⚠️ Scope and Limitations

- The repository contains a front-end implementation; it does not include a dedicated backend server or database.
- Cart and theme preferences are stored in the current browser and are not synchronized across devices.
- Secure user authentication, payment processing, restaurant order submission, and live delivery tracking are not implemented.
- The contact form does not have a configured server-side or email-delivery integration.
- Do not store private credentials or secrets in client-side JavaScript.

## 🔮 Possible Future Improvements

- Add a backend and database for users, menu items, and orders.
- Implement secure authentication and role-based menu administration.
- Add checkout and payment gateway integration.
- Add order confirmation and delivery-status tracking.
- Improve API error handling, validation, accessibility, and automated testing.

## 👩‍💻 Author

**Priyanka Kadam**  
GitHub: [@Priyankakadam136](https://github.com/Priyankakadam136)

## 📄 License

No license file is currently included in this repository. Add a `LICENSE` file if you want to specify permissions for using, modifying, and distributing the project.
