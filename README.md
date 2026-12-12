# E-Commerce Web Application
 E-Commerce Web Application built using **React (Vite), Node.js, Express.js, and MongoDB**.
This application allows users to browse products, explore different categories, view product details, check sale items, and manage their accounts. Admins can also add new products to the database.

## Features

- Responsive Home Page
- Product Categories
- Product Collection
- Product Details
- Product Catalog
- Grid and List View
- Wishlist and Product Filters
- Sale Products
- User Login and Registration
- Admin Add Product Page
- MongoDB Database Integration
- REST API Integration


## Tech Stack

**Frontend:**
- React 19
- Vite
- React Router DOM
- Axios
- Bootstrap 5
- React Icons

**Backend:**
- Node.js
- Express.js
- MongoDB
- Mongoose
- CORS
- Dotenv
- Bcryptjs

## Project Structure

```text
Final_Project_node/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   └── .env
│
├── frontend/
│   ├── index.html
│   ├── vite.config.js
│   └── src/
│       ├── App.jsx
│       ├── main.jsx
│       ├── component/
│       ├── pages/
│       └── admin/
│
└── README.md
```


## Screenshots
![ Screenshots1](screenshots/sceersort1.png) 
![ Screenshots2](screenshots/sceersort2.png) 
![ Screenshots3](screenshots/sceersort3.png) 
![ Screenshots4](screenshots/sceersort4.png) 
![ Screenshots5](screenshots/sceersort5.png) 
![ Screenshots6](screenshots/sceersort6.png) 
![ Screenshots7](screenshots/sceersort7.png) 
![ Screenshots7](screenshots/sceersort8.png) 
![ Screenshots8](screenshots/sceersort9.png)

## Installation



### 1. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend folder:

```env
MONGODB_URI=your_mongodb_connection_string
PORT=3000
```

Start Backend:

```bash
npm run dev
```

Backend URL: `http://localhost:3000`

### 2. Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend URL: `http://localhost:5173`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /allcategory | Get all categories |
| GET | /category | Add sample category |
| POST | /addproduct | Add new product |
| GET | /getproduct | Get all products |

## Frontend Routes

| Route | Page |
|---|---|
| `/` | Home |
| `/collection` | All Collections |
| `/collection/:category` | Category Products |
| `/product/:id` | Product Details |
| `/catalog` | Catalog |
| `/sale` | Sale |
| `/blog` | Blog |
| `/about-us` | About Us |
| `/account` | Login / Register |
| `/addproduct` | Admin Add Product |

## Scripts

**Backend:**
```bash
npm run dev
```

**Frontend:**
```bash
npm run dev
npm run build
npm run preview
npm run lint
```

