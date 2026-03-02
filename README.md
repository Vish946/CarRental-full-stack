🚗 Car Rental Website – MERN Stack

A full-stack Car Rental Booking Web Application built using the MERN Stack (MongoDB, Express.js, React.js, Node.js).
This platform allows users to browse cars, book rentals, and enables admins to manage inventory and bookings through a dedicated dashboard.

By the end of this project, you’ll have a production-ready, scalable car rental system with authentication, booking workflow, and media optimization.

🛠️ Tech Stack

Frontend

⚛️ React.js

React Router

Axios

Tailwind CSS / CSS

Context API

Backend

🟢 Node.js

🚀 Express.js

🔐 JWT Authentication

🗄️ MongoDB with Mongoose

Media & Storage

🖼️ ImageKit (for image storage & optimization)

✨ Key Features
🔐 User Authentication

Secure Sign Up & Login

JWT-based authentication

Protected routes for users & admins

🚘 Car Listings

Browse available cars

Filter by pickup location

Select pickup & return date

Real-time availability check

📅 Booking System

Complete booking workflow

Prevents double booking

View booking history

🧑‍💼 Admin Dashboard

Add new cars to inventory

Upload car images via ImageKit

View & manage all bookings

Manage users (optional enhancement)

🖼️ Media Management

Image uploads handled with ImageKit

Optimized image delivery

Fast loading performance

📂 Project Structure
car-rental-mern/
│
├── client/              # React Frontend
│   ├── src/
│   ├── components/
│   ├── pages/
│   └── context/
│
├── server/              # Node.js + Express Backend
│   ├── models/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   └── configs/
│
└── README.md
⚙️ Installation & Setup
1️⃣ Clone the Repository
git clone https://github.com/your-username/car-rental-mern.git
cd car-rental-mern
2️⃣ Backend Setup
cd server
npm install

Create a .env file inside the server folder:

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
IMAGEKIT_URL_ENDPOINT=your_imagekit_url_endpoint

Run the backend:

npm run server
3️⃣ Frontend Setup
cd client
npm install
npm run dev

The frontend will run on:

http://localhost:5173
🔑 Environment Variables
Variable	Description
MONGO_URI	MongoDB connection string
JWT_SECRET	Secret key for JWT authentication
IMAGEKIT_PUBLIC_KEY	ImageKit public API key
IMAGEKIT_PRIVATE_KEY	ImageKit private API key
IMAGEKIT_URL_ENDPOINT	ImageKit URL endpoint
🔄 API Endpoints Overview
🔐 Auth Routes

POST /api/auth/register

POST /api/auth/login

🚗 Car Routes

GET /api/cars

POST /api/cars (Admin)

DELETE /api/cars/:id (Admin)

📅 Booking Routes

POST /api/bookings

GET /api/bookings/user

GET /api/bookings (Admin)

🧠 Future Enhancements

💳 Online Payments Integration (Stripe / Razorpay)

⭐ Car Ratings & Reviews

📊 Analytics Dashboard

📱 Mobile Responsive Improvements

🔍 Advanced Filtering & Search

🚀 Deployment

You can deploy:

Frontend → Vercel / Netlify

Backend → Render / Railway / VPS

Database → MongoDB Atlas

Media → ImageKit

Make sure to update environment variables in production.

📸 Screenshots

Add screenshots here

/screenshots/home.png
/screenshots/admin-dashboard.png
🤝 Contributing

Contributions are welcome!

Fork the repo

Create a new branch

Make your changes

Submit a Pull Request

📄 License

This project is licensed under the MIT License.

👨‍💻 Author

Built with ❤️ using the MERN Stack.
