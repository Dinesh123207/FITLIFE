<p align="center">
  <img src="./assets/readme-hero.svg" width="100%" alt="FITLIFE — Project Banner" />
</p>

# FITLIFE — Fitness E-Commerce & Leaderboard Web App

## Detailed Summary

PHP and MySQL fitness e-commerce and community web application featuring user registration/login, shop catalog (`shop.php`, `category.php`, `quick_view.php`, `search_page.php`), wishlist, shopping cart, checkout, order history, fitness plans (`gain.php`, `loss.php`, `full.php`), blog, leaderboard, and a full `admin/` management panel (`dashboard.php`, `products.php`, `placed_orders.php`, `users_accounts.php`).

## Architecture / Flow Diagram

```mermaid
flowchart LR
  USER["Shopper / Member Browser"] --> FE["PHP Storefront (home, shop, cart, checkout, blog, leaderboard)"]
  ADM["Admin Browser"] --> AP["Admin Panel (admin/dashboard, products, orders, users)"]
  FE --> DB["MySQL (shop_db.sql)"]
  AP --> DB
  FE --> IMG["uploaded_img/ & images/"]
```

## Process Flow

```mermaid
flowchart TD
  A["1. Import shop_db.sql into MySQL"] --> B["2. Users register/log in & explore catalog or fitness guides"]
  B --> C["3. Items added to wishlist/cart & checked out into orders"]
  C --> D["4. Admin manages products, messages, accounts & order status"]
```

## Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | PHP (modular pages + `components/` + `admin/`) |
| **Database** | MySQL (`shop_db.sql`) |
| **Frontend** | HTML, CSS, JavaScript |

## Getting Started

Import `shop_db.sql` into MySQL and serve the project root via XAMPP, Apache, or `php -S localhost:8000`.
