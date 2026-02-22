FROM node:20-alpine

WORKDIR /frontend

COPY package.json .

RUN npm install

RUN npm i -g serve

COPY . .

RUN npm run build

EXPOSE 3000

# Serve on port 3000 inside container
CMD [ "serve", "-s", "dist", "-l", "3000" ]