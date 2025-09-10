# QShop E-commerce Application

A full-stack e-commerce application built with React and Node.js that allows users to browse products, manage cart, place orders and process payments.

## Tech Stack

### Frontend
- React.js 
- React Router DOM for routing
- Axios for API calls
- TailwindCSS for styling
- Material UI components
- React Icons
- React Alice Carousel
- React Toastify for notifications

### Backend  
- Node.js
- Express.js
- MongoDB with Mongoose ODM
- JSON Web Tokens (JWT) for authentication
- PayPal SDK for payment processing
- Cloudinary for image storage
- Multer for file uploads
- bcrypt.js for password hashing

## Features

- User authentication (register/login/logout)
- Product browsing and searching
- Shopping cart functionality
- Address management  
- Order placement with PayPal integration
- Admin product management
- Responsive design

## API Endpoints

### User Routes
- POST `/api/v1/user/register` - Register new user
- POST `/api/v1/user/login` - User login
- POST `/api/v1/user/logout` - User logout
- GET `/api/v1/user/me` - Get current user details

### Product Routes
- GET `/api/v1/shop/product/all` - Get all products
- POST `/api/v1/admin/product/add` - Add new product (admin only)
- PATCH `/api/v1/admin/product/update/:id` - Update product (admin only)
- DELETE `/api/v1/admin/product/delete/:id` - Delete product (admin only)

### Cart Routes
- POST `/api/v1/shop/cart/add` - Add item to cart
- GET `/api/v1/shop/cart/get` - Get cart items
- PATCH `/api/v1/shop/cart/update` - Update cart item quantity
- DELETE `/api/v1/shop/cart/delete/:productId` - Remove item from cart
- DELETE `/api/v1/shop/cart/clear` - Clear cart

### Address Routes
- POST `/api/v1/shop/address/add` - Add new address
- GET `/api/v1/shop/address/all` - Get all addresses
- PATCH `/api/v1/shop/address/edit/:id` - Edit address
- DELETE `/api/v1/shop/address/delete/:id` - Delete address

### Order Routes
- POST `/api/v1/shop/order/create` - Create new order

## Setup Instructions

1. Clone the repository
```bash
git clone <repository-url>

// ...existing code...

2. Install dependencies for backend
```bash
cd backend
npm install
```

3. Install dependencies for frontend
```bash
cd frontend
npm install
```

4. Create `.env` file in backend directory with following variables:
```env
PORT=9000
MONGODB_LOCAL_URL=mongodb://localhost:27017/qshop
JWT_SECRET=your_jwt_secret
CORS_ORIGIN=http://localhost:5173
PAYPAL_MODE=sandbox
PAYPAL_CLIENT_ID=your_paypal_client_id
PAYPAL_SECRET_KEY=your_paypal_secret_key
ADMIN_EMAIL=admin@qshop.com
ADMIN_PASSWORD=admin123
```

5. Create `.env` file in frontend directory:
```env
VITE_API_BASE_URL=http://localhost:9000/api/v1
```

6. Seed admin user:
```bash
cd backend
node server.js seed
```

7. Start backend server:
```bash
cd backend
npm start
```

8. Start frontend development server:
```bash
cd frontend
npm run dev
```

The application will be available at:
- Frontend: http://localhost:5173
- Backend API: http://localhost:9000

## Project Structure

```
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── store/
│   │   └── utils/
│   ├── package.json
│   └── vite.config.js
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middleware/
│   ├── utils/
│   ├── package.json
│   └── server.js
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License
MIT License

## Contact
Your Name - Piyush Tiwari
Email - tiwaripiyush89555@gmail.com

## Acknowledgments
* [React.js](https://reactjs.org/)
* [Node.js](https://nodejs.org/)
* [MongoDB](https://www.mongodb.com/)
* [Material UI](https://mui.com/)
* [TailwindCSS](https://tailwindcss.com/)