# Safqa — Backend API

**A good deal is never far away.**

This is the REST API behind **Safqa**, an online marketplace for used goods in Bahrain. Sellers list items as a **fixed-price listing** or a **live auction**; buyers browse, bid or buy straight away, and every sale becomes an order. It is built with Node.js, Express and MongoDB, with JWT authentication.

Built as the third project of the General Assembly Software Engineering programme by a team of three.

**Frontend repository:** [Safqa-Frontend](https://github.com/A-Alsaffaf/Safqa-Frontend)

---

## Highlights

- **Race-safe bidding.** A bid is only accepted if the auction's current bid hasn't changed since it was validated (a conditional `findOneAndUpdate`). If two people bid at the same moment, one succeeds and the other gets a `409` and is asked to bid again.
- **Automatic auction closing.** A sweep runs on startup and then every minute. Ended auctions with a winning bid become `Sold` and an order is created for the winner; auctions with no bids become `Closed`. A repair step creates any order that failed to save, so no sale is lost.
- **Buy now for both listing types.** Fixed-price listings and auctions with a buy-now price can be bought instantly, using the same conditional update so an item can't be sold twice.
- **Ownership and role checks on the server.** Only a listing's seller can edit or remove it, sellers can't bid on or buy their own items, and admin-only routes read the user's role from the database (not just the token), so removed admins lose access immediately.
- **Safe image uploads.** Images only, up to 5 MB each, stored with randomised file names.
- **Soft delete.** Removed listings and deleted reports are kept in the database so existing orders and report history keep their details.

## Tech stack

| Area | Tools |
|---|---|
| Runtime & framework | Node.js, Express 5 |
| Database | MongoDB with Mongoose |
| Auth | JSON Web Tokens (24h expiry), bcrypt password hashing |
| Uploads | multer (disk storage) |
| Other | cors, dotenv, morgan |

## Project structure

```
Safqa-Backend/
├── config/        db.js — MongoDB connection
├── middleware/    verifyToken, verifyAdmin, validateObjectId, upload (multer), rateLimiters
├── models/        User, Listing, Bid, Order, Category, Report
├── routes/        auth, listing, bid, order, category, report, watchlist
├── utils/         closeAuction.js — auction sweep and order repair
├── Docs/Assets/   ERD diagram
└── server.js      app setup, routes and the auction timer
```

## Getting started

**Prerequisites:** Node.js and a MongoDB database (local or Atlas).

```bash
git clone https://github.com/A-Alsaffaf/Safqa-Backend.git
cd Safqa-Backend
npm install
```

Create a `.env` file in the project root:

```env
MONGODB_URI=your-mongodb-connection-string
JWT_SECRET=a-long-random-secret
PORT=3000
CLIENT_URL=http://localhost:5173
```

Start the server:

```bash
npm run dev     # with nodemon
npm start       # plain node
```

The API runs at `http://localhost:3000`. To try the admin routes, set a user's `role` to `Admin` directly in the database.

## Data model

![Entity relationship diagram](./Docs/Assets/ERD.svg)

| Model | Key fields |
|---|---|
| **User** | username (unique), email (unique), hashedPassword, role (`User` / `Admin`), watchlist |
| **Listing** | title, description, type (`Fixed` / `Auction`), condition (`New` / `Used` / `Damaged`), status (`Active` / `Sold` / `Closed` / `Removed`), seller, price, buyNowPrice, startingBid, currentBid, currentBidder, winner, startsAt, endsAt, images, categories |
| **Bid** | auction, bidder, amount, placedAt |
| **Order** | listing, buyer, seller, finalPrice, status |
| **Category** | name |
| **Report** | reporter, target listing, reason, description, status (`open` / `reviewed` / `dismissed`), soft-delete flag |

## API endpoints

🔒 = requires a JWT (`Authorization: Bearer <token>`) · 🛡️ = admin only

### Auth
| Method | Route | Description |
|---|---|---|
| POST | `/auth/sign-up` | Create an account |
| POST | `/auth/sign-in` | Log in and receive a JWT |
| GET | `/auth/me` 🔒 | Get the logged-in user |

### Listings
| Method | Route | Description |
|---|---|---|
| GET | `/listings` | All listings that aren't removed (`?filter=Fixed` or `?filter=Auction`) |
| GET | `/listings/enums` | Allowed values for type, condition and status |
| POST | `/listings` 🔒 | Create a listing |
| POST | `/listings/upload` 🔒 | Upload listing images |
| GET | `/listings/my-listings` 🔒 | The logged-in user's listings |
| GET | `/listings/:listingId` | Listing details |
| PUT | `/listings/:listingId` 🔒 | Edit a listing (seller only) |
| DELETE | `/listings/:listingId` 🔒 | Remove a listing (seller only, soft delete) |
| POST | `/listings/:listingId/buy-now` 🔒 | Buy a fixed-price item, or an auction with a buy-now price |

### Bids
| Method | Route | Description |
|---|---|---|
| GET | `/listings/:listingId/bids` | Bid history for an auction |
| POST | `/listings/:listingId/bids` 🔒 | Place a bid |
| GET | `/bids/my-bids` 🔒 | Auctions the user has bid on |

### Watchlist
| Method | Route | Description |
|---|---|---|
| GET | `/watchlist` 🔒 | The user's watchlist |
| POST | `/watchlist/:listingId` 🔒 | Add a listing |
| DELETE | `/watchlist/:listingId` 🔒 | Remove a listing |

### Orders
| Method | Route | Description |
|---|---|---|
| GET | `/orders` 🔒 | The user's orders as buyer or seller |
| GET | `/orders/:id` 🔒 | Order details |
| PUT | `/orders/:id/status` 🔒🛡️ | Update order status |

### Categories
| Method | Route | Description |
|---|---|---|
| GET | `/categories` | All categories |
| GET | `/categories/:categoryId` | One category |
| POST | `/admin/categories` 🔒🛡️ | Create a category |
| PUT | `/admin/categories/:categoryId` 🔒🛡️ | Rename a category |
| DELETE | `/admin/categories/:categoryId` 🔒🛡️ | Delete a category |

### Reports
| Method | Route | Description |
|---|---|---|
| POST | `/listings/:id/reports` 🔒 | Report a listing |
| GET | `/admin/reports` 🔒🛡️ | All reports |
| GET | `/admin/reports/:id` 🔒🛡️ | Report details |
| PUT | `/admin/reports/:id` 🔒🛡️ | Update report status |
| DELETE | `/admin/reports/:id` 🔒🛡️ | Delete a report (soft delete) |
| DELETE | `/admin/listings/:id` 🔒🛡️ | Remove a reported listing |

## Known limitations & next steps

- Uploaded images are stored on the server's disk, so they won't survive a redeploy on hosts that reset the disk. Next step: cloud storage (e.g. S3).
- Rate limiters for auth and general traffic are written (`middleware/rateLimiters.js`) but not yet applied to the routes.
- Bidding, buying and auction closing use conditional updates rather than database transactions.
- No password reset or email notifications yet.

## Team

| Name | GitHub | Responsibilities |
|---|---|---|
| Ahmed Alsaffaf (team lead) | [A-Alsaffaf](https://github.com/A-Alsaffaf) | Listing model and routes, image upload, bidding, buy now, auction closing, watchlist, auth middleware (JWT and admin checks); project planning with GitHub Projects |
| Sayed Ali | [S3lii](https://github.com/S3lii) | Order and Category models and routes, auth routes |
| Mohammed Ali | [BinALI13](https://github.com/BinALI13) | Report model and routes with soft delete, Bid model |

## Credits

Thanks to our instructor [Mr. Omar](https://github.com/omarakamal) and the General Assembly teaching assistants for their guidance and feedback.
