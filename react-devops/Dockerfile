FROM node:20-alpine

# uer with perm to run the app with -S for system user and -G to add the user to the group
RUN addgroup app && adduser -S -G app app

USER app
WORKDIR /app

# copy the package.json from the root before other files 
COPY package*.json ./

USER root

RUN chown -R app:app .

USER app

RUN npm install

COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev"]