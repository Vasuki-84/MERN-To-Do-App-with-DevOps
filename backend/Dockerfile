FROM node:18

WORKDIR /app

# copy package.json & package-lock.json into /app
COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 5000

CMD ["npm", "run","prod"]
