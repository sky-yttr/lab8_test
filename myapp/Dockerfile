# Use official Node LTS base image
FROM node:lts-alpine

# Set working directory
WORKDIR /app

# Copy all files from app/
COPY . .
# Install dependencies
RUN npm install

# Expose port 3000
EXPOSE 3000

#Specify the defautl command to run 
CMD ["node", "server.js"]
