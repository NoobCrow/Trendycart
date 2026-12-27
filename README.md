# Trendycart

**Live demo:** [https://trendycart.vercel.app/](https://trendycart.vercel.app/)

A full-stack fashion e-commerce web app, built as a team project. This is a fork of [Bijoy2406/Trendycart](https://github.com/Bijoy2406/Trendycart).

## Features

- Sign up with email verification, log in, and reset a forgotten password
- Browse men's, women's and kids' categories, search, and view product pages
- Product ratings, shopping cart, payment page and orders
- User profile with picture upload
- Admin tools: add, edit and remove products, list users, approve admins, and view charts

## Tech stack

- **Frontend:** React 18 (Create React App), React Router, Axios, Chart.js, Recharts
- **Backend:** Node.js, Express, Mongoose, JWT, Nodemailer
- **Storage:** MongoDB for data, Cloudinary for images

## Run locally

Create `backend/.env`:

```
MONGODB_URI=
CLOUDINARY_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
USER=
PASS=
```

`USER` and `PASS` are the email account used to send verification and reset emails.

```bash
cd backend
npm install
node index.js        # http://localhost:4001
```

```bash
cd frontend
npm install
npm start            # http://localhost:3000
```

The frontend calls a deployed backend URL. To use your local backend, replace that URL in `frontend/src`.

---

[My portfolio](https://portfolio-lac-omega-lepimsczrp.vercel.app/) | [GitHub](https://github.com/NoobCrow) | [LinkedIn](https://linkedin.com/in/labibfarhan)
