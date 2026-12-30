# WheelDeal

A web app for buying and selling cars. Sellers list vehicles with photos and details; buyers search, save cars to a wishlist and send offers to the seller by email.

## Features

- **Listings:** add, edit and delete cars, with photos stored in Firebase
- **Search:** filter by condition, make and maximum price, or browse by category
- **Wishlist:** save cars and find them in your profile
- **Offers:** send a price offer, which is emailed to the seller
- **Accounts:** sign-up and sign-in with Clerk

In-app chat with Sendbird was started but isn't connected yet.

## Built with

| Part | Technology |
|---|---|
| Frontend | React, Vite, Tailwind CSS |
| Backend | Java 23, Spring Boot |
| Database | PostgreSQL |
| Services | Clerk (sign-in), Firebase Storage (photos), Gmail SMTP (offers) |

## Run it locally

You need Node.js, JDK 23 and PostgreSQL with a database named `cardb`.

```bash
git clone https://github.com/YonAndualem/WheelDeal.git
cd WheelDeal
```

### Backend

Set these environment variables. Never commit their values.

| Variable | Required | Meaning |
|---|---|---|
| `DB_PASSWORD` | Yes | PostgreSQL password |
| `DB_URL` | No | Defaults to `jdbc:postgresql://localhost:5432/cardb` |
| `DB_USERNAME` | No | Defaults to `postgres` |
| `MAIL_USERNAME` | For offers | Gmail address that sends the offer emails |
| `MAIL_PASSWORD` | For offers | Gmail app password for that address |

```bash
cd backend
./mvnw spring-boot:run
```

The API runs at http://localhost:8080, with Swagger docs at http://localhost:8080/swagger-ui.html.

### Frontend

Create `.env.local` in the project root:

```
VITE_API_URL=
VITE_CLERK_PUBLISHABLE_KEY=
VITE_FIREBASE_API_KEY=
```

To use your own Firebase project, also change the values in `Configs/FirebaseConfig.js`.

```bash
npm install
npm run dev
```

Open http://localhost:5173.
