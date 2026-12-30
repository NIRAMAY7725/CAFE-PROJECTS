# DAS CAFE ![Uploading CoffeeDramaGIF.gif…]()

 
A full-stack café website and management system for **DAS CAFE**, combining a customer-facing dining experience with an owner operations workspace.

The project includes a responsive café website, digital menu, customer ordering interface, owner management tools, and a Node.js/Express API backed by MongoDB.

## ✨ Highlights

### Customer experience
- Café landing page with brand information and navigation.
- Digital menu with categorized food and beverage items.
- Customer panel for dine-in and takeaway workflows.
- Table selection and reservation interface.
- Order progress interface for following an order through its stages.
- Contact and customer feedback pages.

### Owner operations
- Dedicated owner portal and café management workspace.
- Point-of-sale (POS) and billing workflows.
- Kitchen order management interface.
- Ingredient, stock, and inventory tracking.
- Recipe and menu-cost calculations.
- Purchase, expense, cash-out, and wastage records.
- Sales records and financial reporting tools.

### Backend and security
- REST API built with Express.
- MongoDB data layer using Mongoose.
- User authentication with JSON Web Tokens.
- Password hashing with bcryptjs.
- Security middleware, HTTP headers, CORS, and rate limiting.
- Request logging, response compression, and centralized error handling.

> Feature availability depends on the configured environment and application state. Review the relevant screens and API routes before deploying this project for live café operations.

## 🧰 Tech Stack

| Layer | Technologies |
| --- | --- |
| Frontend | HTML, CSS, JavaScript |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JSON Web Token (JWT), bcryptjs |
| Security | Helmet, CORS, express-rate-limit |
| Utilities | dotenv, Morgan, compression |
| Development | nodemon |

## 📁 Project Structure

```text
CAFE-PROJECTS/
├── backend/
│   ├── config/          # Database and application configuration
│   ├── controllers/     # Request handlers and business logic
│   ├── middleware/      # Authentication, security, errors, rate limits
│   └── models/          # Mongoose models
├── frontend/
│   └── MAIN/
│       ├── index.html
│       ├── menu.html
│       ├── contact.html
│       ├── user-panel.html
│       ├── owner-panel.html
│       ├── cafe-management.html
│       ├── *.css
│       ├── *.js
│       └── image and icon assets
├── package.json
├── package-lock.json
└── SECURITY.md
```

The repository may contain additional pages and modules beyond the representative structure above.

## ⚙️ Getting Started

### Prerequisites

Install the following before running the project:

- [Node.js](https://nodejs.org/) (use a current LTS release)
- npm (included with Node.js)
- [MongoDB](https://www.mongodb.com/) local instance or MongoDB Atlas database

### 1. Clone the repository

```bash
git clone https://github.com/NIRAMAY7725/CAFE-PROJECTS.git
cd CAFE-PROJECTS
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a `.env` file in the project root. Add the variables expected by the backend configuration and server code. A typical starting point is:

```env
PORT=3000
MONGODB_URI=mongodb://127.0.0.1:27017/das_cafe
JWT_SECRET=replace_with_a_long_random_secret
NODE_ENV=development
```

**Important:** These names are example configuration values. Check the backend source for the exact environment variable names required by your current version. Never commit real credentials, database passwords, or production secrets.

### 4. Start the backend

Development mode (with automatic restart):

```bash
npm run dev
```

Regular start:

```bash
npm start
```

The API server uses the configured `PORT` value. With the example configuration above, it runs at:

```text
http://localhost:3000
```

### 5. Open the frontend

Open `frontend/MAIN/index.html` in a browser for the static website interface.

For local development, you can also serve the frontend directory with a static file server. Keep the backend running separately and configure the frontend API base URL to match your local server.

## 🧪 Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Starts the Node.js server |
| `npm run dev` | Starts the server with nodemon |
| `npm run test:api` | Runs the API test script at `backend/tests/test-api.js` |

Run the API test command with:

```bash
npm run test:api
```

## 🔐 Security Notes

- Keep `.env` out of version control.
- Use a strong, unique `JWT_SECRET` in every deployed environment.
- Use HTTPS when deploying publicly.
- Restrict CORS to trusted frontend origins in production.
- Review authentication and role permissions before exposing owner features.
- Do not use demo credentials or development PINs in a production deployment.
- Back up the MongoDB database regularly.

For vulnerability reporting, see [SECURITY.md](./SECURITY.md).

## 🛠️ Configuration and Deployment

Before deploying:

1. Configure the production MongoDB connection.
2. Set secure environment variables through the hosting provider.
3. Configure the frontend API URL for the deployed backend.
4. Restrict CORS and review rate limits.
5. Serve the frontend over HTTPS.
6. Test customer and owner workflows using non-production data.
7. Verify backups and recovery procedures.

Do not treat the project as production-ready solely because it runs locally. Validate payment, reservation, authentication, data-retention, and operational workflows for your intended environment.

## 🤝 Contributing

Contributions, ideas, and bug reports are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Make and test your changes.
4. Commit: `git commit -m "Add: describe your change"`.
5. Push your branch and open a Pull Request.

## 📌 Project Status

This repository is an actively developed café website and management-system project. Features and setup details may evolve as the application is improved.

## 👨‍💻 Author

**NIRAMAY**  
GitHub: [@NIRAMAY7725](https://github.com/NIRAMAY7725)

## 📄 License

This project currently declares the **ISC** license in `package.json`. See the repository's license information before reusing or distributing the code.
