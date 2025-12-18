# Deployment Guide

## Frontend (Vercel) Environment Variables

Set these environment variables in your Vercel project settings:

```
VITE_BACKEND_URL=https://chatbackend-pvzi.onrender.com
VITE_HOST=https://chatbackend-pvzi.onrender.com
```

## Backend (Render) Environment Variables

Set these environment variables in your Render project settings:

```
DATABASE_URL=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
MESSAGE_KEY=your_message_encryption_key
FRONTEND_URL=https://chat-frontend-83rluh3a5-divyansh-tech-news-projects.vercel.app
PORT=5000
```

## Deployment Steps

### Frontend (Vercel)
1. Connect your GitHub repository to Vercel
2. Set the environment variables above
3. Deploy - Vercel will automatically detect it's a Vite project

### Backend (Render)
1. Connect your GitHub repository to Render
2. Set the environment variables above
3. Set build command: `npm install`
4. Set start command: `npm start`
5. Deploy

## Important Notes

- The backend CORS is now configured using environment variables
- All hardcoded localhost URLs have been replaced with environment variables
- Socket.IO connections will work with the production URLs
- Make sure your MongoDB database is accessible from Render
- The FRONTEND_URL environment variable allows you to easily change the frontend URL without code changes 