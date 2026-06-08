# Property Dealing System

A full-stack Property Dealing System built with React.js, React DOM, Bootstrap, Node.js, Express.js, MongoDB, and EJS. The platform allows users to browse, search, and manage property listings while providing administrators with tools to manage properties and user interactions efficiently.

## Features

### User Features

* Browse available property listings
* Search and filter properties by location, price, and category
* View detailed property information
* Responsive and user-friendly interface
* Contact property dealers through inquiry forms
* Dynamic property updates

### Admin Features

* Add new property listings
* Update existing property information
* Delete property listings
* Manage property records
* Monitor user inquiries

### Technical Features

* RESTful API architecture
* Server-side rendering with EJS
* Client-side interactivity with React.js
* MongoDB database integration
* Responsive design using Bootstrap
* Express.js backend services
* Dynamic routing and data management

## Technology Stack

### Frontend

* React.js
* React DOM
* Bootstrap
* HTML5
* CSS3
* JavaScript (ES6+)

### Backend

* Node.js
* Express.js
* EJS

### Database

* MongoDB
* Mongoose

## Project Structure

```text
property-dealing-system/
│
├── client/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── server/
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   ├── views/
│   ├── middleware/
│   └── app.js
│
├── package.json
├── .env
└── README.md
```

## Installation

### Prerequisites

* Node.js
* MongoDB
* npm

### Clone Repository

```bash
git clone https://github.com/yourusername/property-dealing-system.git
cd property-dealing-system
```

### Install Dependencies

```bash
npm install
```

### Configure Environment Variables

Create a `.env` file in the root directory:

```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/property_dealing_system
```

### Start MongoDB

Ensure MongoDB is running locally or provide a cloud connection string.

### Run the Application

```bash
npm start
```

For development:

```bash
npm run dev
```

The application will be available at:

```text
http://localhost:5000
```

## API Endpoints

### Properties

| Method | Endpoint        | Description        |
| ------ | --------------- | ------------------ |
| GET    | /properties     | Get all properties |
| GET    | /properties/:id | Get property by ID |
| POST   | /properties     | Add new property   |
| PUT    | /properties/:id | Update property    |
| DELETE | /properties/:id | Delete property    |

### Inquiries

| Method | Endpoint   | Description             |
| ------ | ---------- | ----------------------- |
| POST   | /inquiries | Submit property inquiry |
| GET    | /inquiries | Get all inquiries       |

## Key Learning Outcomes

* Building scalable full-stack web applications
* Designing RESTful APIs
* Integrating MongoDB with Node.js applications
* Managing server-side rendering using EJS
* Developing dynamic user interfaces with React.js
* Implementing CRUD operations and database management

## Future Enhancements

* User authentication and authorization
* Property image uploads
* Favorite properties functionality
* Google Maps integration
* Property comparison feature
* Advanced search filters
* Real-time chat between buyers and agents

## Author

Developed as a full-stack web development project demonstrating modern web technologies, database integration, and scalable application architecture.
