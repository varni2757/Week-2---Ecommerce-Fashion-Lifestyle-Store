# Fashion & Lifestyle Store — Week 2 Implementation Plan

> **Workspace:** `WEEK 2-Ecommerce-Fashion & Lifestyle Store`  
> **Official Project Name:** **Fashion & Lifestyle Store**  
> **Status:** Approved — Planning & Design Deliverables Finalized (No application code created)  
> **Stack:** React + Vite · Node.js + Express.js · MongoDB (planned for Phase 7) · HTML, Plain CSS & JavaScript  
> **Currency:** Indian Rupees (`₹`, GST-inclusive)  
> **Figma Wireframes:** `[Add Figma share link here]` *(File name: `Fashion & Lifestyle Store - UI Wireframes`)*

---

## 1. Goal Description

**Fashion & Lifestyle Store** is a modern, responsive e-commerce web application built as your **Week 2 Full-Stack Development (FSD)** project.

Building on Week 1 (a separate React + Vite frontend and Node.js + Express backend), Week 2 finalizes the full planning blueprint before writing application code:

- Identify the **five UI types** and the **seven core website pages** plus customer **user flow**.
- Document structural **wireframes** for **Product List**, **Product Detail**, and **Checkout** (with a placeholder for the editable Figma link and optional `docs/` PNG exports).
- Model the five-table **Mermaid ERD-lite** (`User`, `Product`, `CartItem`, `Order`, `OrderItem`) with one-to-many relationships.
- Document the complete **REST API plan** covering authentication, products (including admin-only CRUD), cart, and orders.
- Clearly separate **MVP** vs. **Stretch** features and record all **20 approved design & `/grill-me` decisions**.
- Keep a clean **8-phase implementation roadmap** and **GitHub / Task 2 submission checklist** ready for when coding starts.

> **Week 2 Checkpoint Scope:** This file (`plan.md`) is strictly a **planning and design document**. No application code, extra files, or Git repositories have been created yet.

---

## 2. User Review & Workspace Notes

> [!IMPORTANT]
> **Planning-Only Scope:** All 20 design decisions (12 original + 8 Task 2 `/grill-me` decisions) are approved and locked in Section 3 below. Week 2 remains focused strictly on planning and design deliverables — no application code has been created.

> [!NOTE]
> **Week 1 Separation:** This workspace is independent from your Week 1 project. When you later approve coding, everything will be scaffolded cleanly inside this folder as separate `frontend/` and `backend/` directories so nothing in Week 1 is modified.

---

## 3. Approved Decisions (All 20 Locked Decisions)

### 3.1 Previously Approved Decisions (1–12)

| # | Decision Area | Approved Choice |
| :- | :--- | :--- |
| 1 | **Styling Method** | **Plain CSS with CSS custom properties** (separate `.css` files under `frontend/src/styles/`). |
| 2 | **Database Timing** | **Local JSON seed data first** in Express; connect **MongoDB (Mongoose)** in **Phase 7**. |
| 3 | **Guest Cart Behavior** | **Allow guest users to Add to Cart** using browser `localStorage`, then **sync with the user's server cart on login**. |
| 4 | **Checkout Scope** | Keep **"Proceed to Checkout" as a summary stub in Week 2**; build full checkout, order placement, and payments in **Week 3**. |
| 5 | **Cart Merge Rule on Login** | **Merge & sum quantities** for matching `(productId, selectedSize, selectedColor)` items, **capped at available `stock`**. |
| 6 | **Card "Add to Cart" UX** | Clicking **Add to Cart** on a `ProductCard` opens a **quick mini size-picker popup** right on the card before adding (prevents accidental wrong sizes). |
| 7 | **Product Image Strategy** | **Local image files** stored inside `frontend/public/images/` (reliable and offline-safe for demos). |
| 8 | **JWT Token Storage** | **`localStorage` + `Authorization: Bearer <token>` header** (beginner-friendly and easy to test in Postman / Thunder Client). |
| 9 | **Ratings & Reviews** | **Static pre-seeded `rating` and `reviewCount`** fields on products only for Week 2 (no review form or separate `Review` collection). |
| 10 | **Shipping & Coupons** | **Free shipping above `₹1,499` (`₹99` flat otherwise)**; no coupon code box in Week 2. |
| 11 | **Seed Catalog Size** | **`16` products total (`4` per category)** so local product images stay crisp and easy to manage. |
| 12 | **Filter & Search Trigger** | **Live auto-filtering** immediately when checkboxes/sort change, with **debounced search** input. |

### 3.2 Task 2 `/grill-me` Decisions (13–20)

| # | Decision Area | Approved Choice |
| :- | :--- | :--- |
| 13 | **Stock & Simultaneous Buyers** | Only allow an order if sufficient stock is available. **Check and reduce stock atomically** during order placement. If two customers try to buy the last item simultaneously, only one succeeds and the other receives an **`"Out of stock"`** rejection (`409 Conflict`). **Stock must never become negative.** |
| 14 | **Price Changes (Before & After Order)** | **Before ordering:** Always use the **current live database price**, never the old cart price or a frontend-submitted price. If the price changed, show the updated price and ask for customer confirmation before placing the order. **After ordering:** Store the actual paid price in **`OrderItem.priceAtPurchase`** so Order History and past receipts always show the original price paid. |
| 15 | **Tax, Mock Payments & Checkout Email** | **Tax (GST):** Keep all product prices **GST-inclusive** — no separate GST line added; display `"Inclusive of all taxes"` in the checkout summary. **Payment:** Support three **mock** payment options — **`UPI`**, **`Card`**, and **`Cash on Delivery`** (no real payment gateway or real card storage). **Email:** Include an **editable `Email` field** in the checkout delivery form, pre-filled from the logged-in user's account. |
| 16 | **Order Statuses, Cancellation & Checkout Login** | **Statuses:** `Pending`, `Confirmed`, `Shipped`, `Delivered`, and `Cancelled`. **Cancellation (MVP):** Customers can cancel orders while `Pending` or `Confirmed`; stock is restored **automatically and only once**. `Shipped` and `Delivered` orders cannot be cancelled through the customer UI. **Login required for checkout:** Guests use the `localStorage` cart; clicking Checkout while logged out redirects to `/login`, merges the guest cart (merge-and-cap rule) after login, and returns them to `/checkout`. |
| 17 | **Admin Product CRUD & UI** | Add all three **admin-only** Product endpoints (`POST /api/products`, `PATCH /api/products/:id`, `DELETE /api/products/:id`). Restrict strictly to `role: "admin"` and return **`403 Forbidden`** for regular customers. Test via **Postman or Thunder Client** using an admin account. Keep the full **Admin Dashboard UI** in **Stretch**. |
| 18 | **Official Cart API URL Paths** | Match the Task 2 PDF contract consistently everywhere: `GET /api/cart`, `POST /api/cart`, `PATCH /api/cart/:id`, `DELETE /api/cart/:id`, plus `POST /api/cart/sync` (guest merge) and `DELETE /api/cart` (clear cart). |
| 19 | **MVP vs. Stretch Scope** | Approved **as-is** (see Section 9). Core shopping, auth, cart, checkout, order management (including cancellation), and admin Product CRUD APIs remain in **MVP**; all listed optional enhancements remain in **Stretch**. |
| 20 | **Branding, Figma Link & GitHub** | Official project title: **`Fashion & Lifestyle Store`**. Include placeholder `[Add Figma share link here]` and optional `docs/` notes for the 5 suggested PNG exports. Keep Git/GitHub setup and submission as a manual checklist section (initialized and pushed later via VS Code Terminal). |

---

## 4. Design System & Brand Guidelines

The look of **Fashion & Lifestyle Store** is **modern, elegant, light, and uncluttered**, letting product photography stand out against a clean white canvas with crisp navy accents and gentle pastel highlights.

### Color Palette

| Role | Color Name | Hex Code | Usage |
| :--- | :--- | :--- | :--- |
| Background | Pure White | `#FFFFFF` | Main page background and card surfaces |
| Secondary Surface | Soft Off-White | `#F8F9FC` | Section bands, footer background, input fills |
| Primary Brand | Deep Navy | `#1B2A4A` | Navbar brand, primary buttons, headings, footer |
| Primary Hover | Midnight Navy | `#121D35` | Hover/active state for primary buttons |
| Pastel Accent 1 | Blush Rose | `#F6E4E1` | Women's Fashion banner tint, sale/new badges |
| Pastel Accent 2 | Soft Sage | `#E3EFE8` | Accessories banner tint, in-stock indicators |
| Pastel Accent 3 | Powder Sky | `#E6EFF7` | Men's Fashion banner tint, promo strip |
| Pastel Accent 4 | Warm Sand | `#F7F1E5` | Footwear banner tint, info callouts |
| Body Text | Slate Gray | `#374151` | Descriptions and secondary labels |
| Muted Text | Cool Gray | `#6B7280` | Meta info, placeholders, captions |
| Border | Mist Gray | `#E5E7EB` | Card borders, dividers, form outlines |
| Error / Alert | Muted Coral | `#C0392B` | Validation messages, out-of-stock alerts |

### Typography, Currency & Imagery

- **Fonts (Google Fonts):**
  - Headings: `Playfair Display` (elegant editorial feel) or `Poppins` (modern geometric)
  - Body & UI: `Inter` (clean, highly readable at small sizes)
- **Currency Formatting (Indian Rupees `₹`, GST-Inclusive):**
  Use JavaScript's built-in `Intl.NumberFormat('en-IN')` so prices always render with proper Indian comma grouping (e.g., `₹1,299`, `₹12,499`, `₹1,05,000`):
  ```js
  export const formatPrice = (amount) =>
    new Intl.NumberFormat('en-IN', {
      style: 'currency',
      currency: 'INR',
      maximumFractionDigits: 0,
    }).format(amount);
  ```
- **Product Images:**
  - Use consistent **4:5 portrait aspect ratio** (`aspect-ratio: 4 / 5; object-fit: cover;`) for apparel cards and **1:1 square** for footwear/accessories so rows always align neatly.
  - Store **local image files inside `frontend/public/images/`** (e.g., `men-navy-shirt-1.jpg`) with a local fallback placeholder (`placeholder.jpg`) so demos work reliably even offline.
- **Responsive Breakpoints:**
  - **Mobile:** `< 640px` (2-column product grid or 1-column cards, hamburger menu, collapsible filter drawer)
  - **Tablet:** `640px – 1023px` (2–3 column product grid, compact top bar)
  - **Desktop:** `≥ 1024px` (4-column product grid, persistent left filter sidebar, full header navigation)

---

## 5. The Five UI Types

Before sketching screens, every web page in **Fashion & Lifestyle Store** maps to one or more of the **five common UI types**:

| UI Type | Simple Meaning | Fashion & Lifestyle Store Example |
| :--- | :--- | :--- |
| **Landing** | Introduces a website, brand, or service and guides users to key actions. | **Home Page** (`/`) |
| **Listing** | Displays a searchable, filterable, or sortable collection of items. | **Product List** (`/products`) |
| **Detail** | Displays complete information and options about one selected item. | **Product Detail** (`/products/:id`) |
| **Form** | Collects structured input and validates data submitted by the user. | **Login** (`/login`), **Register** (`/register`), **Checkout** (`/checkout`) |
| **Dashboard** | Shows a user's or administrator's organized records, statuses, and summaries. | **Order History** (`/orders`) *(Admin area is Stretch)* |

> **Combining UI Types:** A single page can combine more than one UI type. For example, **Cart** (`/cart`) combines a **Listing** of selected products with **Form** controls (quantity steppers, remove button) and a summary card. Likewise, **Product List** combines a **Listing** grid with search/filter **Form** controls.

---

## 6. Page List & Customer User Flow

### 6.1 The Seven Core Fashion & Lifestyle Store Pages (+ Supporting 404 Route)

| No. | Page | Route Path | UI Type(s) | Access | Scope | Purpose & Key Sections |
| :- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Home** | `/` | Landing | Public | Week 2 | Introduces Fashion & Lifestyle Store with sticky navbar (logo, categories, search, cart badge, login), hero banner, 4 category cards (Men's Fashion, Women's Fashion, Accessories, Footwear), featured/trending grid, trust badges, footer. |
| 2 | **Product List** | `/products` (`?category=`, `?search=`, `?sort=`) | Listing + Form | Public | Week 2 | Shows products with debounced search, live auto-updating filters (Category, Price Range in `₹`, Size), sort dropdown, product grid with **View Details** and quick size-picker **Add to Cart**, pagination. |
| 3 | **Product Detail** | `/products/:id` | Detail | Public | Week 2 | Breadcrumb, image gallery (large image + thumbnails), name, seeded star rating & review count, GST-inclusive `₹` price (with MRP & discount %), color swatch & size selectors, available stock, quantity stepper, **Add to Cart**, delivery/return info & key specifications, related products. |
| 4 | **Cart** | `/cart` | Listing + Form | Public *(guest or logged in)* | Week 2 | Shows selected products (thumbnail, title, size/color, unit price in `₹`, quantity `- / +`, remove), order summary card (Subtotal, Shipping — free above `₹1,499` / `₹99` flat, `"Inclusive of all taxes"`, Estimated Total in `₹`, no coupon box), **Continue Shopping**, **Proceed to Checkout**, empty-cart state. |
| 5 | **Checkout** | `/checkout` | Form + Summary | Protected *(login required)* | Summary stub in Week 2 / Full in Week 3 | Collects delivery address (**Name, Phone, editable Email pre-filled from account, Address, City, State, PIN code**) and mock payment (**UPI / Card / COD**), shows live-verified order summary (free shipping above `₹1,499`, else `₹99`, GST-inclusive), handles price-change confirmation, and confirms order placement. |
| 6 | **Order History** | `/orders` | Dashboard | Protected | Week 3 (MVP) | Shows the customer's previous orders newest first (Order ID, date, status badge: `Pending`, `Confirmed`, `Shipped`, `Delivered`, `Cancelled`, item thumbnails, `priceAtPurchase` in `₹`, total paid) plus **Cancel Order** button for `Pending` / `Confirmed` orders. |
| 7 | **Login / Register** | `/login` & `/register` | Form | Public *(redirects if logged in)* | Week 2 | **Login:** Email, Password (show/hide), Sign In, link to Register. **Register:** Full Name, Email, Password, Confirm Password, Create Account, link to Login. Inline validation errors on both. |
| — | **Not Found (404)** | `*` | Landing (utility) | Public | Week 2 | Friendly fallback page with **Back to Home** and **Browse Products** buttons so broken links never show a blank screen. |

### Convenience Category Links (Reuse Product List Page)

Instead of duplicating four separate listing pages, the navbar links pass query parameters to `/products`:
- **Men's Fashion** → `/products?category=mens-fashion`
- **Women's Fashion** → `/products?category=womens-fashion`
- **Accessories** → `/products?category=accessories`
- **Footwear** → `/products?category=footwear`

### 6.2 Customer User Flow

```mermaid
flowchart TD
    Home["1. Home Page (/)"] --> List["2. Product List (/products)\nSearch, Filter & Sort"]
    Home --> Detail["3. Product Detail (/products/:id)"]
    List -- "Click View Details" --> Detail
    List -- "Quick Size-Picker Add" --> Cart["4. Cart (/cart)\nGuest localStorage or Server Cart"]
    Detail -- "Add to Cart" --> Cart
    Cart -- "Continue Shopping" --> List
    Cart -- "Proceed to Checkout" --> AuthCheck{"Logged in?"}
    AuthCheck -- "No (Guest)" --> Auth["7. Login / Register (/login, /register)"]
    Auth -- "POST /api/cart/sync\n(Merge & Cap at Stock)" --> Checkout["5. Checkout (/checkout)\nAddress, Email, Mock Payment"]
    AuthCheck -- "Yes" --> Checkout
    Checkout -- "Price Changed?" --> ConfirmPrice["Show Updated DB Price\nAsk Customer Confirmation"]
    ConfirmPrice -- "Confirmed" --> PlaceOrder["POST /api/orders\nAtomic Stock Check & Reduce"]
    Checkout -- "Prices Current" --> PlaceOrder
    PlaceOrder -- "Success (201)" --> Orders["6. Order History (/orders)\nView Past Orders & Cancel Pending/Confirmed"]
    PlaceOrder -- "Out of Stock (409)" --> Cart
```

> **Guest-to-Checkout Journey:** Guests can freely browse products and build a cart stored in `localStorage`. When they click **Proceed to Checkout**, they are redirected to `/login`. Once authenticated, `POST /api/cart/sync` merges their guest cart into their database cart (summing matching `(productId, selectedSize, selectedColor)` quantities, capped at `Product.stock`) and automatically returns them to `/checkout`.

---

## 7. Wireframes (3 Required Pages)

A wireframe is a simple layout sketch focused on **where elements appear**, not final images or decorations.

- **Editable Figma file name:** `Fashion & Lifestyle Store - UI Wireframes` (desktop frames: `1280 × 800 px`)
- **Figma share link:** `[Add Figma share link here]`
- **Required Figma pages:** `01 - Product List`, `02 - Product Detail`, `03 - Checkout`
- **Optional PNG evidence:** Export frames into `docs/` (see Section 12).

### Wireframe 1: Product List (`/products`)

```text
+------------------------------------------------------------------------+
| FASHION & LIFESTYLE STORE  Home  Products  Cart (2)  Login  [Search Q] |
+------------------------------------------------------------------------+
|  Home / Products / All Fashion                                         |
|  Search Area:  [ Search shirts, kurtas, sneakers...      ] [ Search ]  |
|  Filter Area:  Category: [All v]  Price: [₹0 - ₹5000]  Sort: [Newest v]|
|  [Active: Men's Fashion x] [Clear All]                   16 items      |
+------------------------------------------------------------------------+
|  FILTERS SIDEBAR (240px)  |  PRODUCT GRID (3 cols on desktop)          |
|  (Live auto-filter)       |  +------------+ +------------+ +----------+|
|  -----------------------  |  | [4:5 Img]  | | [4:5 Img]  | | [4:5 Img]||
|  Category                 |  | [NEW]      | |            | | [-20%]   ||
|  [ ] All                  |  | Pastel Top | | Denim Jkt  | | Loafer   ||
|  [x] Men's Fashion        |  | Women      | | Men        | | Footwear ||
|  [ ] Women's Fashion      |  | ₹1,299     | | ₹3,199     | | ₹2,399   ||
|  [ ] Accessories          |  | [View Dtl] | | [View Dtl] | | [View Dt]||
|  [ ] Footwear             |  | [Add Cart] | | [Add Cart] | | [Add Crt]||
|                           |  +------------+ +------------+ +----------+|
|  Price Range (₹)          |   (Add Cart opens mini size-picker popup)  |
|  Min [ 0    ] Max [5000]  |                                            |
|  [======o---------o====]  |  +------------+ +------------+ +----------+|
|                           |  | [4:5 Img]  | | [4:5 Img]  | | [4:5 Img]||
|  Size                     |  | Oxford Sht | | Silk Scarf | | Leather  ||
|  [XS] [S] [M] [L] [XL]    |  | Men        | | Accessory  | | Belt     ||
|                           |  | ₹1,799     | | ₹799       | | ₹1,199   ||
|  [ Reset All Filters ]    |  | [View Dtl] | | [View Dtl] | | [View Dt]||
|                           |  | [Add Cart] | | [Add Cart] | | [Add Crt]||
|                           |  +------------+ +------------+ +----------+|
|                           |         [ < Prev ]  1  2  [ Next > ]       |
+------------------------------------------------------------------------+
|  FOOTER (#1B2A4A) | Contact · Help · © Fashion & Lifestyle Store       |
+------------------------------------------------------------------------+
```

- **Check:** Can a customer search, filter, sort, compare cards (image placeholder, name, `₹` price, **View Details**), and open a product? **Yes.**
- **Mobile adaptation:** Sidebar collapses into a `[ Filter & Sort ]` slide-up drawer; grid switches to 2 columns.

---

### Wireframe 2: Product Detail (`/products/:id`)

```text
+------------------------------------------------------------------------+
| FASHION & LIFESTYLE STORE  Home  Products  Cart (2)  Login  [Search Q] |
+------------------------------------------------------------------------+
|  Home / Men's Fashion / Navy Cotton Slim-Fit Shirt                     |
+------------------------------------------------------------------------+
|                                      |                                 |
|  +---+  +-------------------------+  |  MEN'S FASHION                  |
|  |T1 |  |                         |  |  Navy Cotton Slim-Fit Shirt     |
|  +---+  |                         |  |  ★★★★☆ (4.4 · 38 reviews)       |
|  +---+  |     [ Main Large        |  |                                 |
|  |T2 |  |       Product Image     |  |  ₹1,899   ~~₹2,499~~  (24% OFF) |
|  +---+  |       4:5 Ratio ]       |  |  Inclusive of all taxes         |
|  +---+  |                         |  |                                 |
|  |T3 |  |                         |  |  Color: Navy Blue               |
|  +---+  +-------------------------+  |  (●) Navy  ( ) White  ( ) Sage  |
|                                      |                                 |
|                                      |  Size:                          |
|                                      |  [ S ] [ M* ] [ L ] [ XL ]      |
|                                      |                                 |
|                                      |  Quantity:  [ - ]  1  [ + ]     |
|                                      |  ● In Stock (12 left)           |
|                                      |                                 |
|                                      |  [       ADD TO CART        ]   |
|                                      |  (Full-width Deep Navy #1B2A4A) |
|                                      |                                 |
|                                      |  [ Wishlist (Stretch - Opt.) ]  |
|                                      |  -------------------------------|
|                                      |  v Product Description          |
|                                      |    Breathable 100% cotton weave |
|                                      |    tailored for work & weekend. |
|                                      |  > Delivery Information         |
|                                      |  > Return Policy (7-Day Easy)   |
|                                      |  > Key Specifications & Care    |
+------------------------------------------------------------------------+
|  YOU MAY ALSO LIKE                                                     |
|  +--------------+  +--------------+  +--------------+  +------------+  |
|  | [4:5 Image]  |  | [4:5 Image]  |  | [4:5 Image]  |  | [4:5 Image]|  |
|  | Beige Chinos |  | Leather Belt |  | Tan Loafers  |  | Linen Shirt|  |
|  | ₹2,199       |  | ₹1,199       |  | ₹2,899       |  | ₹1,699     |  |
|  +--------------+  +--------------+  +--------------+  +------------+  |
+------------------------------------------------------------------------+
|  FOOTER (#1B2A4A) | Contact · Help · © Fashion & Lifestyle Store       |
+------------------------------------------------------------------------+
```

- **Check:** Can a customer understand the product, see stock/rating/delivery/returns/specs, pick color/size/quantity, and add to cart? **Yes.** *(Wishlist button is explicitly labelled optional / **Stretch**, not part of the MVP ERD or API.)*
- **Mobile adaptation:** Gallery stacks on top with horizontal thumbnails, followed by details, swatches, size selector, and full-width **Add to Cart**.

---

### Wireframe 3: Checkout (`/checkout`)

```text
+------------------------------------------------------------------------+
| FASHION & LIFESTYLE STORE  [< Back to Cart]    Secure Checkout (Lock)  |
+------------------------------------------------------------------------+
|  Home / Cart / Checkout                                                |
|  CHECKOUT  [ Week 2: Summary Stub · Week 3: Full Order & Mock Payment ]|
+------------------------------------------------------------------------+
|  LEFT COLUMN (Delivery & Payment)      |  ORDER SUMMARY (Sticky Card)  |
|  ----------------------------------    |  +--------------------------+ |
|  1. Delivery Address                   |  | ITEMS (2)                | |
|  +----------------------------------+  |  | [Img] Navy Cotton Shirt  | |
|  | Full Name  [ Aarav Sharma      ] |  |  |   Size: M · Navy · x1    | |
|  | Phone      [ +91 98xxxxxx      ] |  |  |                   ₹1,899 | |
|  | Email      [ aarav@example.com ] |  |  |                          | |
|  |  (pre-filled from account, edit) |  |  | [Img] White Sneakers     | |
|  | Address    [ Street, Apt       ] |  |  |   Size: 9 · White · x1   | |
|  | City  [ Bengaluru ] PIN [560001] |  |  |                   ₹2,999 | |
|  | State [ Karnataka              ] |  |  | -------------------------| |
|  +----------------------------------+  |  | Subtotal          ₹4,898 | |
|                                        |  | Shipping              ₹0 | |
|  2. Payment Method (Mock — No Gateway) |  |   (Free above ₹1,499)    | |
|  +----------------------------------+  |  | Tax  Inclusive of taxes  | |
|  | (●) UPI (GPay / PhonePe / Paytm) |  |  | -------------------------| |
|  | ( ) Credit / Debit Card (mock)   |  |  | TOTAL             ₹4,898 | |
|  | ( ) Cash on Delivery (COD)       |  |  |                          | |
|  +----------------------------------+  |  | [i] Price change notice  | |
|                                        |  |  shown here if DB price  | |
|  * No real card details are stored.    |  |  updated since Cart add  | |
|                                        |  |                          | |
|                                        |  | [     PLACE ORDER      ] | |
|                                        |  | (Full-width Navy #1B2A4A)| |
|                                        |  +--------------------------+ |
|                                        |  Free returns within 7 days   |
+------------------------------------------------------------------------+
|  FOOTER (#1B2A4A) | Contact · Help · © Fashion & Lifestyle Store       |
+------------------------------------------------------------------------+
```

- **Check:** Can a logged-in customer enter Name/Phone/editable Email/Address/City/State/PIN, pick mock COD/UPI/Card, see product names, quantities, subtotal, shipping (`₹0` above `₹1,499`, else `₹99`), `"Inclusive of all taxes"`, total, and place an order (confirming if a DB price changed)? **Yes.**
- **Week 2 Scope Note:** In Week 2, Checkout renders as a clean **summary stub** (per approved decision #4). Full address submission, mock payment, atomic stock deduction, and Order History creation are built in **Week 3**.
- **Mobile adaptation:** Order Summary collapses into a top bar (`Show Order Summary · ₹4,898`), followed by Delivery Address, Mock Payment, and full-width **Place Order**.

---

## 8. System Architecture & Mermaid ERD-lite

### 8.1 Application Flow

```mermaid
flowchart LR
    U["Browser / User"] --> FE["React + Vite Frontend\n(Port 5173)"]
    FE -- "REST API (JSON over HTTP)\nAxios / Fetch + Bearer JWT" --> BE["Node.js + Express API\n(Port 5000)"]
    BE -- "Mongoose ODM\n(Planned Phase 7)" --> DB[("MongoDB Database\n(fashion_lifestyle_store)")]
    FE -. "Guest Cart Fallback" .-> LS[("Browser localStorage")]
```

- **Frontend** handles routing, UI rendering, inline validation, `₹` formatting, and state (`AuthContext` & `CartContext`).
- **Backend** handles validation, `bcryptjs` password hashing, JWT authentication, admin role checks (`403 Forbidden`), search/filter logic, cart merge-and-cap, atomic stock updates, live price verification, and order persistence.
- **Database** (MongoDB) stores exactly the five approved MVP entities.

### 8.2 Basic ERD Terms (Beginner-Friendly)

| Term | Simple Meaning |
| :--- | :--- |
| **Entity / Table** | A group of related records (a collection in MongoDB), such as `User` or `Product`. |
| **Attribute / Field** | A single piece of information inside a table, such as `name`, `price`, or `stock`. |
| **PK — Primary Key** | A unique identifier for each row/document (`_id`). |
| **FK — Foreign Key** | A field that points to the primary key of another table (e.g., `Order.userId` points to `User._id`). |
| **UK — Unique Key** | A field that cannot have duplicate values across records (e.g., `User.email`, `Product.slug`). |
| **One-to-many** | One record in a parent table can be linked to zero, one, or many records in a child table. |

### 8.3 Five-Table Mermaid ERD-lite

```mermaid
erDiagram
    User ||--o{ Order : "places"
    User ||--o{ CartItem : "has"
    Product ||--o{ CartItem : "referenced in"
    Order ||--|{ OrderItem : "contains"
    Product ||--o{ OrderItem : "included in"

    User {
        ObjectId _id PK
        string name
        string email UK
        string passwordHash
        string role
        date createdAt
        date updatedAt
    }

    Product {
        ObjectId _id PK
        string name
        string slug UK
        string category
        string description
        number price
        number mrp
        string currency
        string images
        string sizes
        string colors
        number stock
        number rating
        number reviewCount
        boolean isFeatured
        date createdAt
        date updatedAt
    }

    CartItem {
        ObjectId _id PK
        ObjectId userId FK
        ObjectId productId FK
        string selectedSize
        string selectedColor
        number quantity
        number unitPrice
        date updatedAt
    }

    Order {
        ObjectId _id PK
        ObjectId userId FK
        string customerEmail
        string paymentMethod
        number subtotal
        number shippingFee
        number totalAmount
        string currency
        string status
        string shippingAddress
        date createdAt
    }

    OrderItem {
        ObjectId _id PK
        ObjectId orderId FK
        ObjectId productId FK
        string productName
        string selectedSize
        string selectedColor
        number quantity
        number priceAtPurchase
    }
```

> **Strict Five-Table MVP ERD:** Contains **only** `User`, `Product`, `CartItem`, `Order`, and `OrderItem`. **`Wishlist` and `Review` are intentionally excluded** because they are Stretch features (product ratings in MVP use the static pre-seeded `rating` and `reviewCount` fields on `Product`).

### 8.4 Plain-Language Explanation of the Five Relationships

| # | Parent Table | Child Table | Relationship | Simple Explanation |
| :- | :--- | :--- | :--- | :--- |
| 1 | **`User`** | **`Order`** | One-to-many (`\|\|--o{`) | One customer can place many orders over time, and each order belongs to exactly one customer (`Order.userId`). |
| 2 | **`User`** | **`CartItem`** | One-to-many (`\|\|--o{`) | One logged-in customer can hold many items in their shopping cart, and each cart item belongs to one customer (`CartItem.userId`). |
| 3 | **`Product`** | **`CartItem`** | One-to-many (`\|\|--o{`) | One product (like *Navy Cotton Shirt*) can sit inside many different customers' carts at the same time (`CartItem.productId`). |
| 4 | **`Order`** | **`OrderItem`** | One-to-many (`\|\|--\|{`) | One order contains one or more purchased line items (`OrderItem.orderId`), each storing a snapshot of **`priceAtPurchase`**. |
| 5 | **`Product`** | **`OrderItem`** | One-to-many (`\|\|--o{`) | One product can appear in many past orders across different customers (`OrderItem.productId`). |

### 8.5 Collection Summary & Important Rules

| Entity / Collection | Purpose | Important Rules / Indexes |
| :--- | :--- | :--- |
| **`User`** (`users`) | Stores registered customers and admin accounts (`role`: `"customer"` or `"admin"`). | `email` is unique & lowercased. Never return `passwordHash` in any API response. |
| **`Product`** (`products`) | Stores the 16 catalog items with `category` (`mens-fashion`, `womens-fashion`, `accessories`, `footwear`), GST-inclusive INR pricing (`price`, `mrp`), stock, images, sizes, colors, and seeded ratings. | Text index on `name` + `description` for search; index on `category` + `price` for filters. `stock` must never be `< 0`. |
| **`CartItem`** (`cartItems`) | Links a `User` to a chosen `Product` variant (`selectedSize`, `selectedColor`, `quantity`). | Compound unique key on `(userId, productId, selectedSize, selectedColor)`; `quantity` capped at `Product.stock`. `unitPrice` is only for display — Checkout always re-checks live `Product.price`. |
| **`Order`** (`orders`) | Stores placed orders including `customerEmail` (editable from Checkout), mock `paymentMethod` (`UPI`, `Card`, `COD` — no real card numbers), `subtotal`, `shippingFee` (`₹0` above `₹1,499` / `₹99` flat), GST-inclusive `totalAmount`, `status` (`Pending`, `Confirmed`, `Shipped`, `Delivered`, `Cancelled`), and `shippingAddress`. | Indexed on `userId` + `createdAt` so Order History loads newest first. |
| **`OrderItem`** (`orderItems`) | Stores each purchased line item belonging to an `Order` and references its source `Product`. | Snapshots `productName` and **`priceAtPurchase`** so future product price changes never alter past receipts. |

---

## 9. REST API Plan

**Base URL (Local Development):** `http://localhost:5000/api`

### HTTP Methods Overview

| HTTP Method | Purpose | Fashion & Lifestyle Store Example |
| :--- | :--- | :--- |
| `GET` | Read information | Get all products, view cart, view orders |
| `POST` | Create or submit information | Register user, add to cart, place order, create product (admin) |
| `PATCH` | Update part of an existing record | Change cart quantity, update product (admin), cancel order |
| `DELETE` | Remove a record | Remove a cart item, clear cart, delete product (admin) |

### Standard JSON Response Format

```json
// Success Response
{
  "success": true,
  "message": "Products fetched successfully",
  "data": { }
}

// Error Response
{
  "success": false,
  "message": "Out of stock: Navy Cotton Slim-Fit Shirt has only 0 left",
  "errors": []
}
```

### Common HTTP Status Codes

| Code | Meaning | When Fashion & Lifestyle Store Uses It |
| :--- | :--- | :--- |
| `200 OK` | Success | Fetching data, login, updating cart/product, cancelling an order |
| `201 Created` | Resource created | Registering a user, adding a cart item, creating a product, placing an order |
| `400 Bad Request` | Invalid input | Missing fields, invalid email, quantity `< 1`, bad query param, invalid cancel state |
| `401 Unauthorized` | Not authenticated | Missing or expired JWT token on protected routes |
| `403 Forbidden` | Not authorized | Regular customer (`role: "customer"`) calling an **admin-only** product endpoint, or accessing another user's order/cart item |
| `404 Not Found` | Missing resource | Unknown product ID, category slug, cart item ID, or order ID |
| `409 Conflict` | Business/state conflict | Duplicate email on register, **insufficient stock (`"Out of stock"`)** during order placement, or **price changed** requiring customer confirmation |
| `500 Internal Server Error` | Server issue | Unexpected database or runtime error |

---

### 9.1 Utility & Category Endpoints (Supporting Storefront Routes)

| Method | Path | Login Needed | Request Body | Response | Purpose / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/health` | No (Public) | None | `200` `{ status, dbStatus, timestamp }` | Confirms Express server and MongoDB status. |
| `GET` | `/api/categories` | No (Public) | None | `200` `{ categories: [{ name, slug, count }] }` | Lists the 4 store categories with product counts. |
| `GET` | `/api/categories/:slug` | No (Public) | None | `200` `{ category }` / `404` | Gets one category by slug (e.g., `mens-fashion`). |

---

### 9.2 Authentication Endpoints (`/api/auth`)

Protected endpoints require header: `Authorization: Bearer <jwt_token>` (stored in `localStorage`).

| Method | Path | Login Needed | Request Body | Response | Purpose / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/register` | No (Public) | `{ name, email, password }` | `201` `{ token, user }` / `400`, `409` | Creates customer account (`role: "customer"`), hashes password with `bcryptjs`, rejects duplicate emails with `409`. |
| `POST` | `/api/auth/login` | No (Public) | `{ email, password }` | `200` `{ token, user }` / `401` | Verifies credentials and returns JWT + user profile (no `passwordHash`). |
| `POST` | `/api/auth/logout` | Yes (User) | None | `200` `{ message: "Logged out" }` | Ends session; client deletes JWT from `localStorage`. |
| `GET` | `/api/auth/me` | Yes (User) | None | `200` `{ user }` / `401` | Returns currently signed-in user (`_id`, `name`, `email`, `role`). |

---

### 9.3 Products Endpoints (`/api/products`)

| Method | Path | Login Needed | Request Body | Response | Purpose / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/products` | No (Public) | None *(uses query params)* | `200` `{ items[], pagination }` | Lists products with search, category/price/size filters, sort, and pagination. |
| `GET` | `/api/products/:id` | No (Public) | None | `200` `{ product, relatedProducts[] }` / `404` | Gets full details for one product by `_id` or `slug`. |
| `POST` | `/api/products` | **Yes (Admin only)** | `{ name, slug, category, description, price, mrp, images[], sizes[], colors[], stock, isFeatured }` | `201` `{ product }` / `400`, `401`, `403` | Creates a new product. Returns **`403 Forbidden`** for non-admin users. |
| `PATCH` | `/api/products/:id` | **Yes (Admin only)** | Partial product fields (e.g., `{ price, stock, description }`) | `200` `{ product }` / `400`, `401`, `403`, `404` | Updates an existing product. Returns **`403 Forbidden`** for non-admin users. |
| `DELETE` | `/api/products/:id` | **Yes (Admin only)** | None | `200` `{ message: "Product deleted" }` / `401`, `403`, `404` | Deletes a product. Returns **`403 Forbidden`** for non-admin users. |

> **Admin Endpoint Testing Note:** Because the **Admin Dashboard UI** is a **Stretch** feature, `POST`, `PATCH`, and `DELETE /api/products` will be verified via **Postman or Thunder Client** using a seeded/promoted admin account (`role: "admin"`), plus a negative test confirming a regular customer token receives **`403 Forbidden`**.

**Supported Query Parameters for `GET /api/products`:**

| Parameter | Example | Description |
| :--- | :--- | :--- |
| `category` | `?category=womens-fashion` | Filters by `mens-fashion`, `womens-fashion`, `accessories`, or `footwear`. |
| `search` | `?search=linen` | Case-insensitive keyword search on `name` and `description`. |
| `minPrice` / `maxPrice` | `?minPrice=500&maxPrice=3000` | Filters GST-inclusive INR (`₹`) price range. |
| `size` | `?size=M` | Filters products available in that size. |
| `featured` | `?featured=true` | Returns featured products for Home Page. |
| `sort` | `?sort=price_asc` | `newest` (default), `price_asc`, `price_desc`, `rating`. |
| `page` / `limit` | `?page=1&limit=12` | Pagination controls (default `page=1`, `limit=12`). |

---

### 9.4 Shopping Cart Endpoints (`/api/cart`) — Official Task 2 Contract

| Method | Path | Login Needed | Request Body | Response | Purpose / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GET` | `/api/cart` | Yes (User) | None | `200` `{ items[], itemCount, subtotal, shipping, total, currency: "INR", taxNote }` | Views signed-in user's cart with live product info, server-computed totals (`₹0` shipping above `₹1,499`, else `₹99`), and GST-inclusive note. |
| `POST` | `/api/cart` | Yes (User) | `{ productId, selectedSize, selectedColor, quantity }` | `201` `{ items[], subtotal, shipping, total, ... }` / `400`, `404`, `409` | Adds a product variant to the cart; if the exact variant exists, adds to quantity (capped at `Product.stock`). Rejects if `stock === 0`. |
| `PATCH` | `/api/cart/:id` | Yes (User) | `{ quantity }` | `200` `{ items[], subtotal, shipping, total, ... }` / `400`, `403`, `404`, `409` | Updates quantity (`1` up to `Product.stock`) for cart item `:id`. |
| `DELETE` | `/api/cart/:id` | Yes (User) | None | `200` `{ items[], subtotal, shipping, total, ... }` / `403`, `404` | Removes one cart item belonging to the signed-in user. |
| `POST` | `/api/cart/sync` | Yes (User) | `{ items: [{ productId, selectedSize, selectedColor, quantity }] }` | `200` `{ items[], cappedItems[], subtotal, shipping, total, ... }` | Merges guest `localStorage` cart into server cart on login; sums duplicate variants, **capped at available `stock`**. |
| `DELETE` | `/api/cart` | Yes (User) | None | `200` `{ items: [], itemCount: 0, subtotal: 0, shipping: 0, total: 0 }` | Clears all items from the signed-in user's cart. |

---

### 9.5 Orders Endpoints (`/api/orders`) — Week 3 Full MVP Flow

| Method | Path | Login Needed | Request Body | Response | Purpose / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/orders` | Yes (User) | `{ customerEmail, shippingAddress: { name, phone, address, city, state, pinCode }, paymentMethod: "UPI" \| "Card" \| "COD", confirmPriceChanges?: boolean }` | `201` `{ order, items[] }` / `400`, `401`, `409` | Places an order from the user's server cart. **Re-fetches live DB prices** (returns `409` with updated prices if changed & `confirmPriceChanges` is false). **Atomically checks & reduces `Product.stock`** (`stock >= quantity`; returns `409 "Out of stock"` if another buyer won the last item). Snapshots **`OrderItem.priceAtPurchase`**, calculates GST-inclusive total + shipping (`₹0` above `₹1,499`, else `₹99`), and clears the cart. |
| `GET` | `/api/orders` | Yes (User) | None | `200` `{ orders[] }` / `401` | Returns the signed-in user's order history sorted newest first, including status badges and `priceAtPurchase` totals. |
| `GET` | `/api/orders/:id` | Yes (User) | None | `200` `{ order, items[] }` / `401`, `403`, `404` | Returns full receipt details for one order owned by the signed-in user (returns `403` for another user's order). |
| `PATCH` | `/api/orders/:id/cancel` | Yes (User) | None | `200` `{ order }` / `400`, `401`, `403`, `404` | Cancels an order owned by the signed-in user **only if status is `Pending` or `Confirmed`**. Uses an **atomic status transition** so `Product.stock` is restored **automatically and only once**. Rejects `Shipped` or `Delivered` orders with `400`. |

---

### 9.6 Sample JSON Payloads

**`GET /api/products?category=mens-fashion&maxPrice=2500&sort=price_asc` (`200 OK`):**
```json
{
  "success": true,
  "message": "Products fetched successfully",
  "data": {
    "items": [
      {
        "_id": "66f1a2b3c4d5e6f7a8b9c001",
        "name": "Navy Cotton Slim-Fit Shirt",
        "slug": "navy-cotton-slim-fit-shirt",
        "category": "mens-fashion",
        "price": 1899,
        "mrp": 2499,
        "currency": "INR",
        "images": ["/images/men-navy-shirt-1.jpg"],
        "sizes": ["S", "M", "L", "XL"],
        "colors": ["Navy", "White"],
        "stock": 12,
        "rating": 4.4,
        "reviewCount": 38,
        "isFeatured": true
      }
    ],
    "pagination": { "page": 1, "limit": 12, "totalItems": 4, "totalPages": 1 }
  }
}
```

**`POST /api/auth/register` (`201 Created`):**
```json
// Request
{ "name": "Aarav Sharma", "email": "aarav@example.com", "password": "StrongPassword123" }

// Response
{
  "success": true,
  "message": "Account created successfully",
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "user": { "_id": "66f1a2b3c4d5e6f7a8b9d100", "name": "Aarav Sharma", "email": "aarav@example.com", "role": "customer" }
  }
}
```

**`POST /api/cart` (`201 Created`):**
```json
// Request
{ "productId": "66f1a2b3c4d5e6f7a8b9c001", "selectedSize": "M", "selectedColor": "Navy", "quantity": 1 }

// Response
{
  "success": true,
  "message": "Item added to cart",
  "data": {
    "items": [
      {
        "id": "66f1a2b3c4d5e6f7a8b9e500",
        "productId": "66f1a2b3c4d5e6f7a8b9c001",
        "name": "Navy Cotton Slim-Fit Shirt",
        "image": "/images/men-navy-shirt-1.jpg",
        "selectedSize": "M",
        "selectedColor": "Navy",
        "unitPrice": 1899,
        "quantity": 1,
        "lineTotal": 1899
      }
    ],
    "itemCount": 1,
    "subtotal": 1899,
    "shipping": 0,
    "total": 1899,
    "currency": "INR",
    "taxNote": "Inclusive of all taxes"
  }
}
```

**`POST /api/orders` (`201 Created` & `409 Conflict` Price-Change Example):**
```json
// Request
{
  "customerEmail": "aarav@example.com",
  "shippingAddress": {
    "name": "Aarav Sharma",
    "phone": "+91 9876543210",
    "address": "42 MG Road, Apt 3B",
    "city": "Bengaluru",
    "state": "Karnataka",
    "pinCode": "560001"
  },
  "paymentMethod": "UPI",
  "confirmPriceChanges": false
}

// 409 Conflict if DB price changed since item was added to cart
{
  "success": false,
  "message": "Some item prices have changed. Please review and confirm before placing your order.",
  "data": {
    "priceChanges": [
      { "productId": "66f1a2b3c4d5e6f7a8b9c001", "name": "Navy Cotton Slim-Fit Shirt", "oldCartPrice": 1899, "currentDbPrice": 2199 }
    ]
  }
}
```

### 9.7 Beginner-Friendly Security Checklist

- Hash passwords with **`bcryptjs`** before saving — never store plain-text passwords.
- Never trust prices, totals, shipping fees, or user `role` sent from the frontend.
- Keep `JWT_SECRET` and `MONGO_URI` in `.env` and ignore `.env` in `.gitignore`.
- Commit `.env.example` with empty placeholder keys only.
- Enable **CORS** specifically for `http://localhost:5173`.
- Validate request bodies (email format, password length `>= 8`, quantity `>= 1`, valid PIN code, valid payment method enum, valid order status transitions).
- Enforce ownership checks (`userId === req.user.id`) on `/api/cart/:id`, `/api/orders/:id`, and `/api/orders/:id/cancel`.
- Enforce role checks (`req.user.role === "admin"`, else `403 Forbidden`) on `POST`, `PATCH`, and `DELETE /api/products`.

---

## 10. MVP vs. Stretch Scope

MVP is the essential working version that **must** be finished first. Stretch contains optional enhancements attempted **only after** MVP is complete and tested. *(Approved as-is — no items moved between groups.)*

| **MVP (Must Finish)** | **Stretch (Optional Later)** |
| :--- | :--- |
| Home, Product List (search, filter, sort, pagination) & Product Detail pages | **Wishlist** (and separate `Wishlist` table) |
| Register / Login / Logout with JWT (`localStorage` + `Bearer` header) | **Customer Reviews form** (separate `Review` table — MVP uses static seeded `rating` & `reviewCount`) |
| Guest `localStorage` cart + Database cart + merge-and-cap sync on login | **Admin Dashboard UI** (browser forms — MVP uses Postman / Thunder Client API only) |
| Full Checkout (Week 2 summary stub → Week 3 full flow) with mock `UPI` / `Card` / `COD`, GST-inclusive pricing, atomic stock update & live price re-check | **Product Image Upload** (cloud storage instead of local `/public/images/`) |
| Order History (`/orders`) with `priceAtPurchase` snapshot & customer order cancellation (`Pending` / `Confirmed`) | **3D Product Viewer**, **Coupon Codes**, **Real Payment Gateway**, **Cloud Deployment / Extra Analytics** |
| Admin-only Product CRUD REST APIs (`POST`, `PATCH`, `DELETE /api/products`) | **User Profile / Account Settings page** (`/account`) |

---

## 11. Decisions & Risks (`/grill-me` Review)

These key edge cases and risks were reviewed one at a time during the `/grill-me` design check:

| Risk / Question | Decision & How Fashion & Lifestyle Store Handles It |
| :--- | :--- |
| **1. Two customers buy the last item at the same time** | Check and decrement stock **atomically** in MongoDB during order placement (`findOneAndUpdate({ _id, stock: { $gte: qty } }, { $inc: { stock: -qty } })`). Only one succeeds; the second gets `409 Conflict` (`"Out of stock"`). Stock can never become negative. *(In-memory seed phase tests single-threaded checks; MongoDB enforces atomic updates in Phase 7 / Week 3.)* |
| **2. Product price changes after adding to cart** | **Before order:** Server ignores cart/frontend prices and recalculates from live `Product.price`. If changed, return `409` with the diff and require customer confirmation (`confirmPriceChanges: true`). **After order:** Save paid price in `OrderItem.priceAtPurchase` so past receipts never change. |
| **3. Guests vs. logged-in cart & ordering** | Guests can add to a `localStorage` cart for smooth browsing, **but must log in to check out / place an order**. Redirect to `/login` → call `POST /api/cart/sync` (merge & sum duplicate variants, capped at `stock`) → return to `/checkout`. |
| **4. Double-clicking "Cancel Order" restoring stock twice** | Use an **atomic status transition** (`findOneAndUpdate({ _id, userId, status: { $in: ["Pending", "Confirmed"] } }, { $set: { status: "Cancelled" } })`). Only the single request that actually flips the status to `Cancelled` restores stock. `Shipped` and `Delivered` orders cannot be cancelled via customer UI. |
| **5. Customers tampering with prices or calling admin APIs** | Server computes all subtotals, shipping (`₹0` > `₹1,499` / `₹99`), and GST-inclusive totals from DB values. Admin Product routes check `req.user.role === "admin"` and return `403 Forbidden` to regular customers. |
| **6. Real card details / payment security** | All three payment options (`UPI`, `Card`, `COD`) are **mock only** — no real payment gateway and no card numbers, CVVs, or UPI PINs are sent to or stored in the database. |
| **7. Tax & shipping confusion** | All product prices are **GST-inclusive** (`"Inclusive of all taxes"` shown in Product Detail, Cart, and Checkout — no surprise tax added at Checkout). Shipping rule is consistent everywhere: free above `₹1,499`, else `₹99` flat. |
| **8. Scope getting too big for one semester** | Wishlist, Customer Reviews form, Admin Dashboard UI, image uploads, 3D viewer, coupon codes, real payments, cloud deployment/analytics, and `/account` are strictly locked in **Stretch** so the core **MVP** finishes cleanly. |

---

## 12. Optional `docs/` Folder — Supporting Images

The `docs/` folder is **optional** supporting evidence. It does **not** replace the written plan or Mermaid code in `plan.md`. If you export images later, use these suggested file names:

| Suggested File Name | Image |
| :--- | :--- |
| `docs/product-list-wireframe.png` | Exported Figma Product List frame |
| `docs/product-detail-wireframe.png` | Exported Figma Product Detail frame |
| `docs/checkout-wireframe.png` | Exported Figma Checkout frame |
| `docs/fashion-lifestyle-store-erd.png` | Exported Mermaid ERD diagram image |
| `docs/fashion-lifestyle-store-user-flow.png` | Exported Mermaid User Flow diagram image |

---

## 13. Proposed Folder Structure (When Approved for Coding)

> Reminder: **None of these code files are created yet.**

```text
WEEK 2-Ecommerce-Fashion & Lifestyle Store/
├── plan.md                         # This planning document (Task 2 checkpoint)
├── docs/                           # Optional exported PNG evidence
├── .gitignore                      # Ignores node_modules, .env, dist
│
├── frontend/                       # React + Vite application
│   ├── index.html
│   ├── package.json
│   ├── vite.config.js              # Dev server + optional /api proxy
│   ├── .env.example                # VITE_API_BASE_URL=http://localhost:5000/api
│   ├── public/
│   │   └── images/                 # 16 local fashion product & banner images
│   └── src/
│       ├── main.jsx                # React root + BrowserRouter + Context providers
│       ├── App.jsx                 # Route definitions (7 core pages + 404)
│       ├── styles/
│       │   ├── variables.css       # Color palette, fonts, spacing, breakpoints
│       │   ├── global.css          # Reset, typography, buttons, utility classes
│       │   └── responsive.css      # Mobile & tablet adjustments
│       ├── utils/
│       │   ├── formatPrice.js      # INR (₹) formatter using Intl.NumberFormat
│       │   └── api.js              # Shared fetch/axios helper + Bearer JWT header
│       ├── context/
│       │   ├── AuthContext.jsx     # Tracks logged-in user, token, login/logout
│       │   └── CartContext.jsx     # Cart state (localStorage + /api/cart sync)
│       ├── components/
│       │   ├── Navbar.jsx          # Fashion & Lifestyle Store logo, Home, Products, categories, search, Cart, Login
│       │   ├── Footer.jsx          # Deep Navy footer with Contact, Help & © Fashion & Lifestyle Store
│       │   ├── HeroBanner.jsx      # Home page editorial banner
│       │   ├── CategoryCard.jsx    # Pastel category card linking to /products?category=...
│       │   ├── ProductCard.jsx     # 4:5 image, ₹ price, View Details, Add to Cart trigger
│       │   ├── QuickSizePicker.jsx # Mini popup on ProductCard to choose size/color
│       │   ├── FilterSidebar.jsx   # Debounced search, category, price, size filters
│       │   ├── CartItemRow.jsx     # Quantity stepper & remove button on /cart
│       │   ├── LoadingSpinner.jsx  # Clean loading state indicator
│       │   └── EmptyState.jsx      # Friendly message when search/cart/orders is empty
│       └── pages/
│           ├── HomePage.jsx
│           ├── ProductListingPage.jsx
│           ├── ProductDetailsPage.jsx
│           ├── CartPage.jsx
│           ├── CheckoutPage.jsx        # Summary stub in Week 2 / full flow in Week 3
│           ├── OrderHistoryPage.jsx    # MVP Week 3 (status badges + cancel action)
│           ├── LoginPage.jsx
│           ├── RegisterPage.jsx
│           └── NotFoundPage.jsx
│
└── backend/                        # Node.js + Express REST API
    ├── package.json
    ├── .env.example                # PORT, MONGO_URI, JWT_SECRET, CLIENT_URL
    ├── server.js                   # Entry point: connects DB & starts Express
    └── src/
        ├── app.js                  # Express app, CORS, JSON parser, routes, error handler
        ├── config/
        │   └── db.js               # Mongoose connection helper (Phase 7)
        ├── data/
        │   └── seedProducts.js     # 16 items (4 per category) with INR prices & ratings
        ├── models/                 # Mongoose schemas (5-table ERD — Phase 7 / Week 3)
        │   ├── User.js
        │   ├── Product.js
        │   ├── CartItem.js
        │   ├── Order.js
        │   └── OrderItem.js
        ├── routes/
        │   ├── healthRoutes.js
        │   ├── categoryRoutes.js
        │   ├── productRoutes.js    # Public GET + Admin POST/PATCH/DELETE
        │   ├── authRoutes.js
        │   ├── cartRoutes.js       # Option A: /api/cart, /:id, /sync
        │   └── orderRoutes.js      # Week 3: POST, GET, GET /:id, PATCH /:id/cancel
        ├── controllers/
        │   ├── categoryController.js
        │   ├── productController.js
        │   ├── authController.js
        │   ├── cartController.js
        │   └── orderController.js
        ├── middleware/
        │   ├── authMiddleware.js   # Verifies Bearer JWT token
        │   ├── adminMiddleware.js  # Checks role === "admin" (else 403 Forbidden)
        │   └── errorMiddleware.js  # Unified JSON error response formatter
        └── scripts/
            └── seed.js             # Populates MongoDB with 16 products + test admin user
```

---

## 14. Step-by-Step Implementation Roadmap (8 Phases)

Follow these 8 small phases in order once you approve starting implementation:

### Phase 1: Project Setup & Git Hygiene
- **What:** Create `frontend/` (`npm create vite@latest`) and `backend/` (`npm init -y`), install core packages (`react-router-dom`, `express`, `cors`, `dotenv`, `bcryptjs`, `jsonwebtoken`, later `mongoose`), add `.gitignore` + `.env.example`.
- **Check:** Both `frontend` (`http://localhost:5173`) and `backend` (`http://localhost:5000/api/health`) start cleanly with zero errors.

### Phase 2: Design Tokens, Layout Shell & Routing
- **What:** Add `variables.css` (white, Deep Navy `#1B2A4A`, soft pastel palette, fonts), `global.css`, `formatPrice.js`, `Navbar.jsx`, `Footer.jsx`, and `App.jsx` routes for the 7 core pages (+ 404).
- **Check:** Every navbar link switches pages smoothly and shrinks cleanly on mobile.

### Phase 3: Seed Data & Product REST APIs
- **What:** Create **16 products** (`4` per category) with GST-inclusive `₹` prices, static seeded `rating` & `reviewCount`, and matching local images in `frontend/public/images/`. Build `GET /api/categories`, `GET /api/products` (search/filter/sort/pagination), `GET /api/products/:id`, plus admin-only `POST`, `PATCH`, `DELETE /api/products` (`403 Forbidden` for customers).
- **Check:** Public `GET` returns sorted filtered JSON; Postman admin test succeeds; customer token gets `403`.

### Phase 4: Storefront Pages (Home, Product List & Product Detail)
- **What:** Build `HomePage`, `ProductListingPage` (live auto-updating filters + debounced search + URL query sync + `View Details`), and `ProductDetailsPage` (thumbnails, color/size pickers, stock, quantity, delivery/returns/specs, related products).
- **Check:** Typing `"shirt"` (debounced), toggling categories, adjusting price, switching images/sizes all work smoothly without an Apply button.

### Phase 5: Shopping Cart Functionality (Option A Contract)
- **What:** Create `CartContext.jsx` (guest `localStorage` cart, subtotal, free shipping above `₹1,499` / `₹99` flat, GST-inclusive note), `QuickSizePicker.jsx`, live navbar badge, and `CartPage.jsx` with Checkout summary stub. Wire backend cart routes (`GET /api/cart`, `POST /api/cart`, `PATCH /api/cart/:id`, `DELETE /api/cart/:id`, `DELETE /api/cart`).
- **Check:** Quick size-picker works on cards; guest cart survives refresh; totals recalculate cleanly.

### Phase 6: Login & Register Pages + JWT Authentication
- **What:** Implement `POST /api/auth/register`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`, and `POST /api/cart/sync` with `bcryptjs` and `localStorage` Bearer JWT. Redirect logged-out guests clicking Checkout to `/login`, merge-and-cap cart on login, then return to `/checkout`.
- **Check:** Duplicate email returns `409`; login merges guest cart without exceeding `stock`; user name shows in navbar.

### Phase 7: MongoDB Integration & Week 3 Orders Flow
- **What:** Connect MongoDB Atlas / local MongoDB (`MONGO_URI` in `backend/.env`), implement the 5 Mongoose models (`User`, `Product`, `CartItem`, `Order`, `OrderItem`), run `seed.js`, and build full Checkout + Order History (`/orders`) with editable pre-filled email, mock `UPI`/`Card`/`COD`, live price-change confirmation (`409`), atomic stock reduction (`409 "Out of stock"`), `OrderItem.priceAtPurchase` snapshots, and atomic single-restore order cancellation (`PATCH /api/orders/:id/cancel`).
- **Check:** Restarting server preserves data; simultaneous last-item order allows only one buyer; double-cancel restores stock once; past receipts keep `priceAtPurchase`.

### Phase 8: Responsive Polish, Accessibility & Final QA
- **What:** Test mobile (`375px`), tablet (`768px`), and desktop (`1280px`). Verify image ratios, fallbacks, focus rings, navy/white contrast, loading states, and empty states.
- **Check:** Zero console errors, zero horizontal scroll on mobile, clean production build.

---

## 15. Verification Plan (Post-Implementation)

```bash
# 1. Frontend production build check
cd frontend && npm run build

# 2. Frontend lint check (if configured)
cd frontend && npm run lint

# 3. Backend startup smoke check
cd backend && node server.js

# 4. REST API smoke tests (PowerShell / curl / Postman / Thunder Client)
curl http://localhost:5000/api/health
curl http://localhost:5000/api/categories
curl "http://localhost:5000/api/products?category=mens-fashion&sort=price_asc"
```

- **Admin & RBAC Checks (Postman / Thunder Client):** Verify `POST / PATCH / DELETE /api/products` return `201/200` for `role: "admin"`, `403 Forbidden` for `role: "customer"`, and `401 Unauthorized` without a token.
- **Cart & Order Checks:** Verify all 6 `/api/cart` paths, guest→login merge-and-cap redirect to `/checkout`, GST-inclusive summary, mock `UPI`/`Card`/`COD`, `409` price-change confirmation, atomic last-item stock safety (`stock >= 0`), `priceAtPurchase` immutability, and single-restore cancellation (`Pending`/`Confirmed` only; `Shipped`/`Delivered` blocked).

---

## 16. Git / GitHub Setup & Submission Checklist (Manual)

You will initialize the Git repository and push to GitHub yourself later via **VS Code Terminal**.

- [ ] Open the project folder in VS Code Terminal.
- [ ] Run `git init` to initialize the repository (when ready).
- [ ] Confirm `.gitignore` excludes `node_modules/`, `.env`, and `dist/`. *(Never commit passwords, API secrets, or `.env` files!)*
- [ ] Review `plan.md` (and optional `docs/` PNGs if exported).
- [ ] Check that `[Add Figma share link here]` has been replaced with your live Figma share link once created.
- [ ] Stage files: `git add plan.md` *(and `docs/` if created)*.
- [ ] Commit with a clear message: `git commit -m "Week 2: complete Fashion & Lifestyle Store planning"`.
- [ ] Connect your GitHub repository (`git remote add origin <your-repo-url>`) and push (`git push -u origin main`).
- [ ] Open the GitHub repository in a browser and verify `plan.md` renders cleanly (including Mermaid User Flow and ERD diagrams).

---

## 17. Task 2 Submission Checklist

- [x] Seven Fashion & Lifestyle Store pages listed (Home, Product List, Product Detail, Cart, Checkout, Order History, Login / Register)
- [x] Five UI types understood and documented (`Landing`, `Listing`, `Detail`, `Form`, `Dashboard`)
- [x] Customer User Flow diagram included
- [ ] Product List wireframe created in Figma *(ASCII draft complete; replace `[Add Figma share link here]` once built in Figma)*
- [ ] Product Detail wireframe created in Figma *(ASCII draft complete; replace link once built)*
- [ ] Checkout wireframe created in Figma *(ASCII draft complete; replace link once built)*
- [x] Five-table Mermaid ERD created (`User`, `Product`, `CartItem`, `Order`, `OrderItem`)
- [x] All five one-to-many relationships shown and explained in simple English
- [x] `Wishlist` and `Review` excluded from MVP ERD
- [x] REST API plan completed for auth, products (public + admin CRUD), cart (Option A paths), and orders (incl. cancellation) with Method, Path, Login Needed, Request Body, and Response columns
- [x] `/plan` reviewed and saved in `plan.md`
- [x] `/grill-me` completed (all 8 questions answered) and all 20 decisions recorded
- [x] MVP and Stretch features identified and approved
- [x] `plan.md` saved in repository root
- [ ] `plan.md` pushed to GitHub *(pending manual Git init & push in VS Code Terminal)*

---

## Next Step

All **Week 2 planning and design updates** for **Fashion & Lifestyle Store** are now finalized in `plan.md` with zero application code created. When you're ready, finish your editable Figma wireframes (replace `[Add Figma share link here]`), optionally export the 5 PNGs to `docs/`, push `plan.md` to GitHub via VS Code Terminal, and let me know whenever you want to begin **Phase 1 (Project Setup & Git Hygiene)**.
