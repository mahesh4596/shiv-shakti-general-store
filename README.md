# Shiv Shakti General Store

**Shiv Shakti General Store** is a full-stack online grocery and daily essentials shopping platform built with React, Node.js, Express, and MongoDB, featuring Razorpay payment integration, Cloudinary image management, and an Admin Panel.

- **Live Website:** [https://ssgs-delta.vercel.app/](https://ssgs-delta.vercel.app/)
- **Backend API:** [https://ssgs-backend.onrender.com/api](https://ssgs-backend.onrender.com/api)

---

## Key Features

- **Product Catalog & Details:** Browse groceries and daily essentials on the home page with dedicated product detail views.
- **Shopping Cart & Checkout:** Add, update, and remove items in the cart with a streamlined checkout flow.
- **User Authentication:** Secure user signup and login with `bcryptjs` password hashing and Google Auth support.
- **Razorpay Payment Integration:** Online payment processing powered by Razorpay.
- **Order History:** Customers can view their past orders and order statuses.
- **Admin Panel:** Manage products (with Cloudinary image uploads via Multer) and view customer orders.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 7, Tailwind CSS 3, React Router DOM v7, Axios, Lucide React |
| **Backend** | Node.js, Express 5, `bcryptjs`, `multer`, `nodemailer`, `cors`, `dotenv` |
| **Database** | MongoDB, Mongoose 9 |
| **Payments & Cloud** | Razorpay, Cloudinary (`multer-storage-cloudinary`), Google Auth Library |
| **Deployment** | Vercel (Frontend), Render (Backend) |

---

## Project Structure

```text
shiv-shakti-general-store/
├── frontend/                 # React + Vite frontend
│   ├── public/               # Static assets (SHOP LOGO.png)
│   ├── src/
│   │   ├── config/url.js     # Backend API base URL
│   │   ├── components/       # Reusable UI components
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── ProductDetail.jsx
│   │   │   ├── Cart.jsx
│   │   │   ├── Checkout.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Signup.jsx
│   │   │   ├── OrderHistory.jsx
│   │   │   ├── Admin.jsx
│   │   │   ├── PrivacyPolicy.jsx
│   │   │   └── Terms.jsx
│   │   ├── App.jsx
│   │   └── main.jsx
│   └── package.json
│
└── backend/                  # Node.js + Express backend
    ├── models/               # Mongoose schemas
    ├── routes/               # Express routers (auth, products, orders, payment)
    ├── index.js              # App entry point and MongoDB connection
    ├── seed.js               # Database seed script
    └── package.json
```

---

## API Endpoints

- **Auth (`/api/auth`):** User registration and login (`routes/auth.js`)
- **Products (`/api/products`):** Fetch, create, update, and delete products (`routes/products.js`)
- **Orders (`/api/orders`):** Create and fetch customer orders (`routes/orders.js`)
- **Payment (`/api/payment`):** Razorpay order creation and payment verification (`routes/payment.js`)

---

## Local Setup

### 1. Clone the repository
```bash
git clone <your-repo-url>
cd shiv-shakti-general-store
```

### 2. Backend Setup (`backend`)
```bash
cd backend
npm install
```

Create a `.env` file in `backend/` with your configuration:
```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
RAZORPAY_KEY_ID=your_razorpay_key_id
RAZORPAY_KEY_SECRET=your_razorpay_key_secret
```

*(Optional)* Seed the database:
```bash
node seed.js
```

Start the backend server:
```bash
npm run dev
```

### 3. Frontend Setup (`frontend`)
```bash
cd ../frontend
npm install
npm run dev
```

*(Optional)* Update [frontend/src/config/url.js](frontend/src/config/url.js) to point to `http://localhost:5000/api` for local development.
