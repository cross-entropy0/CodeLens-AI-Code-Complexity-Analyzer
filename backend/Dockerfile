# Backend Dockerfile
FROM node:20-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install --omit=dev

# Copy application files
COPY . .

# Expose port
EXPOSE 5001

# Start the application
CMD ["node", "server.js"]

# Environment variables
ENV MONGODB_URI=your_mongodb_uri
ENV JWT_SECRET=your_secret_key
ENV JWT_EXPIRE=7d
ENV GEMINI_API_KEY=your_gemini_api_key
ENV CLIENT_URL=http://localhost:5173
ENV VITE_API_URL=http://localhost:5001/api
