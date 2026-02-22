# Get the base image
FROM node:20-alpine

# Set the working directory
WORKDIR /backend

# copy the package.json file
COPY package*.json ./

# Install the dependencies
RUN npm install

# Copy the source code
COPY . .

# Expose the port (match server PORT)
EXPOSE 8000

# Start the application (production)
CMD [ "node", "index.js" ]