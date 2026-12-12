# ShopBrain

**Hack the North 2025 — Runner-Up** · [Demo video](https://www.youtube.com/watch?v=LXimHf0KU6w)

ShopBrain turns a single product photo into a publish-ready Shopify listing, and returns live shipping rates at checkout from a 3D bin-packing optimizer.

## What it does

- **Image analysis:** Gemini Vision reads the photo and extracts product details (type, materials, dimensions, styles).
- **Listing generation:** writes the title, description, tags and A/B title/description variants.
- **Shipping optimization:** a custom 3D bin-packing algorithm chooses the box mix for an order; Shopify's Carrier Service calls our webhook to get live rates at checkout.
- **One-click publishing:** pushes the finished listing to Shopify through the Admin API.

## Project structure

```
HTN25/
├── frontend/                  # React + Vite + Tailwind
│   └── src/
│       ├── App.jsx            # upload, review and publish flow
│       ├── ShippingCalculator.jsx
│       ├── ShippingOptimizer.jsx
│       └── auth.js            # JWT login
├── backend/image-analysis/    # Node.js + Express API
│   ├── server.js
│   ├── routes/                # auth, upload, S3, MongoDB, shipping, Shopify, carrier service
│   ├── services/              # Gemini, MongoDB, shipping optimizer
│   └── .env.example
├── optimizer_standalone.js    # bin-packing optimizer, runnable on its own
├── algorithm.md               # how the optimizer works
└── docs/database-schema.md    # original data-model design (see note below)
```

## Getting started

```bash
# Backend
cd backend/image-analysis
npm install
cp .env.example .env   # add your keys
npm run dev

# Frontend (in a second terminal)
cd frontend
npm install
npm run dev
```

## Tech stack

- **Frontend:** React, Vite, Tailwind CSS
- **Backend:** Node.js, Express, JWT auth, Multer uploads
- **Storage:** MongoDB (product data), AWS S3 (images)
- **AI:** Google Gemini Vision
- **E-commerce:** Shopify Admin API, Shopify Carrier Service

## Main API routes

| Route | Purpose |
|---|---|
| `POST /api/auth/login` | Get a JWT |
| `POST /api/direct-upload` | Upload a product photo and run Gemini analysis |
| `GET/POST /api/db/products` | Read and save products in MongoDB |
| `POST /api/shipping/calculate` | Run the bin-packing optimizer for an order |
| `POST /api/shopify/shipping-rates` | Carrier Service webhook that returns live checkout rates |
| `POST /api/publish/:productId` | Publish a listing to Shopify |

## Environment variables

See `backend/image-analysis/.env.example`: AWS credentials and region, MongoDB URI, database and collection, Gemini model and API key, Shopify shop name and access token, and port.

## A note on the database

Product data is stored in **MongoDB** (`services/mongoDBService.js`). `docs/database-schema.md` is the DynamoDB design we started with early in the hackathon, before switching to MongoDB.
