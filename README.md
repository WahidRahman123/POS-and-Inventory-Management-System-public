# POS & Inventory Management System

A full-stack POS and inventory management system designed to streamline sales and inventory operations for small to medium-sized businesses. This application allows real-time stock tracking, role-based user management, sales processing, and reporting in a user-friendly interface.

## Features

- **Point of Sale (POS)**: Fast and secure transaction processing.  
- **Inventory Management**: Stock tracking with automatic alerts for low stock.  
- **Product & Category Management**: Add, edit, and categorize products easily.  
- **User Management**: Role-based access for admins and cashiers.  
- **Reporting & Analytics**: Generate sales and inventory reports for informed business decisions.  
- **Responsive Design**: Works seamlessly on desktop and tablet devices.   

## Installation

1. Clone the repository:

```bash
git clone https://github.com/WahidRahman123/POS-and-Inventory-Management-System-public.git
```

2. Install dependencies for both backend and frontend:

```bash
# Backend
cd server
npm install

# Frontend
cd ../client
npm install
```

3. Create a `.env` file in the backend folder with the following variables:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
PORT=4000
```

4. Create a `.env` file in the frontend folder with the following variables:

```env
VITE_BACKEND_URI=http://localhost:4000
```

5. Start the development servers:

```bash
# Backend
cd server
node server.js

# Frontend
cd ../client
npm run dev
```

6. Open [http://localhost:5173](http://localhost:5173) to view the app in the browser.

## Tech Stack

* **Frontend:** React.js, Tailwind CSS, Redux, Redux Thunk
* **Backend:** Node.js, Express.js
* **Database:** MongoDB
* **Authentication:** JWT-based
* **Other:** RESTful APIs, Responsive Design

## Project Structure

```
POS-and-Inventory-Management-System-public/
│
├── client/          # React frontend
└── server/           # Node.js + Express backend
```

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request.

