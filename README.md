Project 2 - Thrift Happens is a full-stack thrift store application built with:

React TypeScript, Express MongoDB, Mongoose Axios, The application allows users to:

View clothing items, Add items to a shopping cart, Add new inventory items, Edit existing inventory items, Delete inventory items and Store product data in MongoDB.

Project structure

Backend/ – Express + TypeScript API and Mongoose model (port 3000)
Frontend/ – Vite + React + TypeScript app

A. Configure MongoDB
1.Create a free cluster on MongoDB Atlas and a database user.
2.Allow your IP address under Network Access.
3.Copy your connection string from Atlas (Connect > Drivers).
4.In the Backend folder, copy the link to .env and fill it in with your username and password:
MONGO_URI=mongodb+srv://:@.mongodb.net/ PORT=3000

B. Seed the original 50 products
The original catalogue is in Frontend/src/data/data.json. In MongoDB Compass (or Atlas > Browse Collections), connect to your database, create the products collection, and import data.json into it. You should end up with 50 documents with ids 1 to 50.

C. Install dependencies cd Backend npm install cd ../Frontend npm install

D. Start both servers (two terminals)

Backend: cd Backend npm run dev
Frontend: cd Frontend npm run dev

Open the frontend URL shown in the terminal (usually http://localhost:5174).

## API endpoints

- `GET /data` – return all products
- `POST /data` – create a product
- `PATCH /data/:id` – update a product by numeric id
- `DELETE /data/:id` – delete a product by numeric id