<p align="center">
  <img src="client/public/favicon.svg" alt="Logo" width="96" />
</p>

<h1 align="center">Sunglasses E-commerce App</h1>

<p align="center">
  A full-stack online shop for sunglasses: browse and filter products, add them to a cart, pay with PayPal, and manage the catalogue and orders from an admin panel.
</p>

<p align="center">
  <a href="https://sunglasses-ecommerce-app.vercel.app/"><b>🌐 Live demo</b></a>
</p>

> The API runs on Render's free tier. If nobody has used it for a while, the first request can take up to a minute while the server wakes up.

![Home page](docs/screenshots/home.jpg)

## Screenshots

| Product listing with filters | Product details and reviews |
| --- | --- |
| ![Product listing](docs/screenshots/listing.jpg) | ![Product details](docs/screenshots/product-details.jpg) |

<p align="center">
  <img src="docs/screenshots/mobile.jpg" alt="Mobile view" width="260" />
  <br />
  <sub>Mobile layout</sub>
</p>

## Features

**Shop**

- Register, log in and log out (JWT in an `httpOnly` cookie)
- Product listing with filters (shape, lens, gender, brand, material) and sorting, kept in the URL so a filtered page can be shared
- Pages by gender and by brand, and keyword search
- Product details with star ratings and written reviews
- Cart saved on the server, so it is still there after a reload or on another device
- Saved delivery addresses
- Checkout with PayPal (sandbox), order history and order details
- Stock check on payment: "Only N items left" badges, and an order fails if a product sold out in the meantime
- Responsive layout with a mobile menu

**Admin**

- Add, edit and delete products, with image upload to Cloudinary
- See all orders and change their status
- Role-based routes: only admins can open the `/admin` pages

## Architecture

```mermaid
flowchart LR
    subgraph Client["Client · Vercel"]
        UI["React 18 + React Router<br/>Tailwind · Radix UI"]
        Store["Redux Toolkit<br/>auth · products · cart<br/>address · orders · reviews"]
        UI <--> Store
    end

    subgraph Server["API · Render"]
        API["Express REST API<br/>/api/auth · /api/shop · /api/admin"]
        Auth["JWT cookie<br/>auth middleware"]
        API --- Auth
    end

    DB[("MongoDB Atlas<br/>users · products · carts<br/>orders · addresses · reviews")]
    CDN["Cloudinary<br/>product images"]
    PP["PayPal<br/>Orders API (sandbox)"]

    Store -- "Axios, withCredentials" --> API
    API -- Mongoose --> DB
    API -- "image upload (Multer)" --> CDN
    API -- "create / capture order" --> PP
```

## Checkout flow

```mermaid
flowchart LR
    A["Add to cart"] --> B["Cart<br/>stored in MongoDB"]
    B --> C["Checkout<br/>pick an address"]
    C --> D["POST /order/create<br/>order saved as pending"]
    D --> E["PayPal<br/>user approves payment"]
    E --> F["/shop/paypal-return"]
    F --> G["POST /order/capture"]
    G --> H["Stock reduced<br/>cart deleted<br/>order confirmed"]
    H --> I["Payment success page"]
```

## Tech stack

| Layer | Tools |
| --- | --- |
| Frontend | React 18, React Router 6, Redux Toolkit, Vite, Tailwind CSS, Radix UI (shadcn/ui), Axios |
| Backend | Node.js, Express, Mongoose, JSON Web Tokens, bcrypt, Multer |
| Services | MongoDB Atlas, Cloudinary, PayPal REST API |
| Hosting | Vercel (client), Render (API) |

## Project structure

```text
client/
  src/
    components/   # admin-view, shopping-view, common and ui (Radix-based) components
    pages/        # route pages: auth, shop, admin, not-found
    store/        # Redux Toolkit slices: auth, admin/*, shop/*
    config/       # form fields, filter options, brand list
server/
  controllers/    # request handlers, grouped by auth / shop / admin
  models/         # Mongoose schemas: User, Product, Cart, Order, Address, Review
  routes/         # Express routers
  helpers/        # Cloudinary and PayPal clients
  server.js       # app setup, CORS, database connection
```

## Running locally

You need Node.js 18+, a MongoDB database (local or Atlas), a Cloudinary account and a PayPal developer (sandbox) app.

```bash
git clone https://github.com/GGarenov/ecommerce-app.git
cd ecommerce-app

# API
cd server
npm install
npm run dev          # http://localhost:5000

# Client, in a second terminal
cd client
npm install
npm run dev          # http://localhost:5173
```

Create `server/.env`:

```env
MONGODB_URI=mongodb+srv://...
JWT_SECRET_KEY=...
CLOUDINARY_CLOUD_NAME=...
CLOUDINARY_API_KEY=...
CLOUDINARY_API_SECRET=...
PAYPAL_CLIENT_ID=...
PAYPAL_CLIENT_SECRET=...
FRONTEND_DEPLOYED_URL=http://localhost:5173
```

Create `client/.env`:

```env
VITE_APP_BACKEND_URL=http://localhost:5000
```

Note: the API's CORS setting in `server/server.js` allows only the deployed site. Add `http://localhost:5173` there when you run the client locally.
