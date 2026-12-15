# Rental-Booking Platform

A full-stack rental booking platform built with Node.js, Express and MongoDB, with separate **guest** and **host** roles. Hosts can list, edit and delete properties with photos; guests can browse stays, view details and save favourites.

> **Live demo:** _add your deployed link here_

## Screenshots

| Home list | Home details |
|-----------|--------------|
| _add screenshot_ | _add screenshot_ |

| Host dashboard | Favourites |
|----------------|------------|
| _add screenshot_ | _add screenshot_ |

## Features

**Authentication and security**
- Signup with server-side validation (name, email, strong password, confirm password, user type, terms)
- Passwords hashed with bcrypt (12 salt rounds)
- Session-based login, with sessions stored in MongoDB so they survive server restarts
- Role-based access (guest or host); `/host` routes require login
- Duplicate email detection

**Guest**
- Browse all listed homes
- View detailed information for each home
- Add and remove homes from a favourites list

**Host**
- Add a home with name, price, location, rating, description and photo
- Edit or delete your own listings
- Old photo is removed from disk when it is replaced
- View a list of your registered homes

**Other**
- Image upload with Multer (PNG/JPG/JPEG only, randomized filenames)
- Custom 404 and 500 error pages
- Reusable EJS partials (head, navbar, error messages)
- Responsive UI styled with Tailwind CSS

## Tech Stack

| Layer | Technology |
|-------|------------|
| Runtime | Node.js |
| Framework | Express 5 |
| Templating | EJS |
| Database | MongoDB Atlas (native `mongodb` driver) |
| Sessions | express-session + connect-mongodb-session |
| Auth | bcryptjs |
| Validation | express-validator |
| File uploads | Multer |
| Styling | Tailwind CSS |
| Dev tooling | nodemon |

## Project Structure

```
Airbnb with Mongodb/
├── app.js                 # App entry: middleware, sessions, routes, DB connection
├── controller/
│   ├── authController.js  # Login, signup, logout, validation
│   ├── hostcontroller.js  # Add / edit / delete homes
│   ├── usercontroller.js  # Browse homes, details, favourites
│   └── error.js           # 404 and 500 handlers
├── models/
│   ├── home.js            # Home data-access methods
│   └── user.js            # User and favourites data-access methods
├── routes/
│   ├── authRouter.js
│   ├── hostRouter.js
│   └── userRouter.js
├── utils/
│   ├── database.js        # MongoDB connection helper
│   └── path.js            # Root directory helper
├── views/                 # EJS templates (auth, store, host, partials)
├── public/                # Static assets and compiled Tailwind CSS
└── uploads/               # Uploaded home photos
```

The project follows the **MVC** pattern: models handle data, controllers handle logic, EJS views handle presentation.

## Getting Started

### Prerequisites
- Node.js 18 or later
- A MongoDB Atlas cluster (or a local MongoDB instance)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Ansh862/Airbnb.git
cd "Airbnb/Airbnb with Mongodb"

# 2. Install dependencies
npm install
```

### Configure the database

Open `utils/database.js` and replace `MONGO_URL` with your own MongoDB connection string:

```js
const MONGO_URL = "mongodb+srv://<username>:<password>@<cluster>.mongodb.net/airbnb";
```

Never commit real credentials to a public repository.

### Run

```bash
npm start
```

The app runs at **http://localhost:3001**.

## Routes Overview

| Method | Route | Description | Access |
|--------|-------|-------------|--------|
| GET | `/` | List all homes | Public |
| GET | `/homes/:homeId` | Home details | Public |
| GET / POST | `/signup` | Register a new account | Public |
| GET / POST | `/login` | Log in | Public |
| GET | `/logout` | Log out | Logged in |
| GET / POST | `/favourites` | View or add favourites | Logged in |
| POST | `/favourites/:homeId` | Remove a favourite | Logged in |
| GET / POST | `/host/add-home` | Add a home | Logged in |
| GET | `/host/host-home-list` | Your listed homes | Logged in |
| GET | `/host/edit-home/:homeId` | Edit form | Logged in |
| POST | `/host/edit-home` | Save edits | Logged in |
| POST | `/host/host-home-list/:homeId` | Delete a home | Logged in |

## Design Decisions

- **Embedded documents:** each user document stores copies of their favourite and hosted homes, which makes reads fast without joins. When a host edits or deletes a listing, `updateMany` with the positional `$` operator and `$pull` keeps every user's favourites in sync.
- **Native MongoDB driver:** data access is written directly with the driver instead of an ODM, to learn how queries and `ObjectId` handling work.
- **MongoDB-backed sessions:** the server holds session state, and the browser holds only a session ID cookie.

## Roadmap

- [ ] Booking flow with date ranges and availability
- [ ] Change password and forgot password
- [ ] Move secrets to environment variables (`.env`)
- [ ] Ownership checks on edit and delete
- [ ] CSRF protection and secure cookie settings
- [ ] Search, filters and pagination
- [ ] Cloud image storage (Cloudinary or S3)
- [ ] Reviews and ratings from guests

## Author

**Ansh** - [GitHub](https://github.com/Ansh862)

## License

ISC
