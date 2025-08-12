# Natours - Tour Booking API

A comprehensive tour booking application built with Node.js, Express, and MongoDB. This application provides both a RESTful API and a web interface for managing tours, users, reviews, and bookings.

## 🚀 Features

### Core Functionality
- **Tour Management**: Create, read, update, and delete tours with detailed information
- **User Authentication**: JWT-based authentication with role-based access control
- **Review System**: Users can leave reviews and ratings for tours
- **Booking System**: Secure tour booking with Stripe payment integration
- **Email Notifications**: Automated email sending for password resets and welcome messages
- **File Upload**: Image upload functionality for tours and user profiles

### Security Features
- **Rate Limiting**: API rate limiting to prevent abuse
- **Data Sanitization**: Protection against NoSQL injection and XSS attacks
- **Security Headers**: Helmet.js for enhanced security
- **Input Validation**: Comprehensive input validation and sanitization
- **Password Hashing**: Secure password storage with bcrypt

### Performance & Optimization
- **Compression**: Response compression for better performance
- **Caching**: Efficient data caching strategies
- **Image Processing**: Automatic image resizing and optimization
- **Database Indexing**: Optimized database queries

## 🛠️ Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (JSON Web Tokens)
- **Payment**: Stripe API
- **Email**: Nodemailer
- **File Upload**: Multer with Sharp for image processing
- **Template Engine**: Pug
- **Frontend**: Vanilla JavaScript with Parcel bundler
- **Security**: Helmet, express-rate-limit, mongo-sanitize, xss-clean

## 📋 Prerequisites

- Node.js (version 10 or higher)
- MongoDB database
- Stripe account (for payment processing)
- Email service (for sending emails)

## 🚀 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd natours
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Environment Setup**
   Create a `config.env` file in the root directory with the following variables:
   ```env
   NODE_ENV=development
   PORT=3000
   DATABASE=mongodb://localhost:27017/natours
   DATABASE_PASSWORD=your_password
   JWT_SECRET=your_jwt_secret_key
   JWT_EXPIRES_IN=90d
   JWT_COOKIE_EXPIRES_IN=90
   EMAIL_FROM=your_email@example.com
   EMAIL_PASSWORD=your_email_password
   STRIPE_SECRET_KEY=your_stripe_secret_key
   STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

## 📚 API Documentation

### Authentication Endpoints

#### Register User
```http
POST /api/v1/users/signup
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "passwordConfirm": "password123"
}
```

#### Login User
```http
POST /api/v1/users/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

### Tour Endpoints

#### Get All Tours
```http
GET /api/v1/tours
```

#### Get Single Tour
```http
GET /api/v1/tours/:id
```

#### Create Tour (Admin only)
```http
POST /api/v1/tours
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "name": "The Forest Hiker",
  "duration": 5,
  "maxGroupSize": 25,
  "difficulty": "easy",
  "price": 397,
  "summary": "Breathtaking hike through the Canadian Banff National Park",
  "description": "Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur.",
  "imageCover": "tour-1-cover.jpg",
  "images": ["tour-1-1.jpg", "tour-1-2.jpg", "tour-1-3.jpg"],
  "startDates": ["2024-01-15", "2024-02-15", "2024-03-15"]
}
```

### Review Endpoints

#### Get Reviews for a Tour
```http
GET /api/v1/tours/:tourId/reviews
```

#### Create Review
```http
POST /api/v1/tours/:tourId/reviews
Authorization: Bearer <jwt_token>
Content-Type: application/json

{
  "review": "Great tour! Highly recommended.",
  "rating": 5
}
```

### Booking Endpoints

#### Create Booking
```http
POST /api/v1/bookings/checkout-session/:tourId
Authorization: Bearer <jwt_token>
```

## 🎯 Available Scripts

- `npm start` - Start the production server
- `npm run dev` - Start the development server with nodemon
- `npm run start:prod` - Start the production server
- `npm run debug` - Start the server with debugging
- `npm run watch:js` - Watch and bundle JavaScript files
- `npm run build:js` - Build JavaScript files for production

## 📁 Project Structure

```
natours/
├── controllers/          # Route controllers
├── models/              # Database models
├── routes/              # API routes
├── utils/               # Utility functions
├── views/               # Pug templates
├── public/              # Static files (CSS, JS, images)
├── dev-data/            # Development data and templates
├── app.js               # Express app configuration
├── server.js            # Server entry point
└── package.json         # Dependencies and scripts
```

## 🔧 Configuration

### Database Configuration
The application uses MongoDB with Mongoose. Make sure to:
- Set up a MongoDB database
- Configure the connection string in `config.env`
- Set up proper indexes for optimal performance

### Email Configuration
Configure your email service in `config.env`:
- `EMAIL_FROM`: Sender email address
- `EMAIL_PASSWORD`: Email service password

### Stripe Configuration
For payment processing:
- Set up a Stripe account
- Configure webhook endpoints
- Add your Stripe keys to `config.env`

## 🚀 Deployment

### Production Deployment
1. Set `NODE_ENV=production` in your environment
2. Configure your production database
3. Set up proper security measures
4. Use a process manager like PM2
5. Set up reverse proxy (Nginx/Apache)

### Environment Variables for Production
```env
NODE_ENV=production
PORT=3000
DATABASE=mongodb://your_production_db_url
JWT_SECRET=your_very_secure_jwt_secret
JWT_EXPIRES_IN=90d
JWT_COOKIE_EXPIRES_IN=90
EMAIL_FROM=your_production_email
EMAIL_PASSWORD=your_production_email_password
STRIPE_SECRET_KEY=your_stripe_secret_key
STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request


