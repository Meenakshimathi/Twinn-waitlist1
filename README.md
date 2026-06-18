
AI-Twinn-Join-Waitlist
A full-stack waitlist application built with React, Node.js, Express, and MongoDB. Users can join the AI Twin waitlist 
by submitting their details through a responsive frontend form. The backend stores the submitted information in MongoDB Atlas.

Features
Join Waitlist Form
Full Name Collection
Email Address Collection
Brand / Business Information
Phone Number Collection
MongoDB Atlas Integration
REST API with Express.js
React Frontend
CORS Enabled
Environment Variable Configuration
Cloud Deployment Ready

Tech Stack
   Frontend
    React.js
    Axios
   Backend
     Node.js
     Express.js
     Mongoose
   Database 
     MongoDB Atlas
 
Backend Setup
Navigate to backend folder:
cd backend
Install dependencies:
npm install
Create a .env file:
PORT=5000
MONGO_URI=your_mongodb_connection_string
Run backend:
npm run dev
Expected Output:
MongoDB Connected
Server Running on 5000

Frontend Setup
Navigate to frontend folder:
cd frontend
Install dependencies:
npm install
Run frontend:
npm start
Expected Output:
Local: http://localhost:3000  

API Endpoint
Join Waitlist
POST
/api/waitlist/join
Request Body:
{
  "fullName": "Meenakshi",
  "email": "test@gmail.com",
  "business": "AI Twin",
  "phone": "9876543210"
}
Response:
{
  "success": true,
  "message": "Joined Waitlist Successfully"
}
MongoDB Schema
{
  fullName: String,
  email: String,
  business: String,
  phone: String,
  createdAt: Date
}

Deployment
Backend
Google Cloud Run
Render
Railway
Frontend
Firebase Hosting
Vercel
Netlify
     
