### Task 1: Build a Custom Node.js App Image
#### Requirements: 
1.  `mkdir myapp/` ---> create a new directory myapp/
2. - `cd myapp/` ---> to be inside myapp/\
     `touch server.js`  ---> to create server.js \
     `nano server.js`---> to edit the file and add simple javascript code
   -  `npm init -y`---> to initialize package.json file
3. `touch Dockerfile` and `nano Dockerfile` ---> to create and edit  Dockerfile
   Inside the Dockerfile we put the following instructions that the dockerfile will follow:\
   `# Use official Node LTS base image`\
    `FROM node:lts-alpine`

    `# Set working directory`\
    `WORKDIR /app`

    `# Copy all files from app/`\
    `COPY . .`

    `# Install dependencies`\
    `RUN npm install`

    `# Expose port 3000`\
    `EXPOSE 3000`

    `# Specify the default command to run`\
    `CMD ["node", "server.js"]`

#### Test 
- `docker build -t myapp:latest .` ---> to build an image from dockerfile
- ![alt text](image.png)

### Task 2: Persistent Data with Volumes
-  `docker run -d 
  --name mydb 
  -v mysql_data:/var/lib/mysql 
  -e MYSQL_ROOT_PASSWORD=root123 
  mysql:latest` ---> created and started a MySQL Docker container named "database" with root password "root123"