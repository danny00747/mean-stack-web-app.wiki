# Installation manual

**Step 1** : clone this git repository 

**Step 2** : install node and npm on your machine

**Step 3** : install Angular CLI

**Step 3** : install MongoDB and possibly MongoDB Compass or anything MongoDB GUI

**Step 4** : go in root folder and run this command `npm install`

**Step 4** : go in the root of the client-side folder and run this command `npm install`

**Step 5** : to start the express server, go in the root folder and run this command `nodemon` if the latter is not installed, install it using this command `npm install nodemon` 

**Step 6** : to start the angular app, go in the root of the client-side folder and run this command `npm start`

The express server might not run because it can't find the `.env` file with the JWT secret key so you will need to create an `.env` in root directory and inside this file have this variable : `JWT_KEY=***`. The *** represents anything you want as your jwt secret. 

The `.env` should have the following variables : 

```js 
DB_HOST=xxx or localhost:27017
DB_PASS=xxx
PORT=xxx
JWT_KEY=xxx
ADMIN_ID=xxx
ADMIN_PSD=xxx
ADMIN_PSEUDO=xxx
NODE_ENV=xxx

MONGODB_URI = xxx
```