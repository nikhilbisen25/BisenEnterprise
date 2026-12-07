# Bisen Enterprise: commerce platform + AI catalog pipeline

A full-stack storefront for a clothing business, with an AI pipeline that turns supplier PDF catalogs into product listings.

## Features
- **Storefront (React):** product browsing, cart, wishlist, orders
- **API (Node.js / Express + MongoDB):** JWT auth (bcrypt), admin middleware, cart, wishlist and order routes, Firebase Admin
- **Payments:** Razorpay order creation and server-side signature verification
- **Media:** uploads to AWS S3 (multer-s3); Redis for caching
- **Catalog pipeline (Python):** `pdf2image` → YOLOv8 product detection → Gemini extraction → images to S3 → per-product JSON for the store seeder
- **Docker:** Dockerfiles for frontend and backend, plus `docker-compose.yml`

## Structure
```
Frontend/   React app
Backend/    Express API (routes, controllers, models, middleware), scripts/process_catalog.py
```

## Run
```bash
cd Backend && npm install && npm start      # needs MONGO_URI, JWT_SECRET, RAZORPAY_*, AWS_*, REDIS_URL in .env
cd Frontend && npm install && npm run dev
```
