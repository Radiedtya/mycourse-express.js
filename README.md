# Project Structure

```
express-fullstack/
├── backend-express
│   ├── controllers
│   │   ├── LoginConroller.js
│   │   ├── RegisterController.js
│   │   └── UserController.js
│   ├── middlewares
│   │   └── auth.js
│   ├── prisma
│   │   ├── client
│   │   │   └── index.js
│   │   ├── migrations
│   │   │   ├── 20260814102248_users
│   │   │   │   └── migration.sql
│   │   │   └── migration_lock.toml
│   │   └── schema.prisma
│   ├── routes
│   │   └── index.js
│   ├── utils
│   │   └── validators
│   │       ├── auth.js
│   │       └── user.js
│   ├── index.js
│   ├── package-lock.json
│   ├── package.json
│   ├── prisma.config.ts
│   └── skills-lock.json
├── frontend-react
│   ├── public
│   │   └── vite.svg
│   ├── src
│   │   ├── assets
│   │   │   └── react.svg
│   │   ├── components
│   │   │   └── SidebarMenu.jsx
│   │   ├── context
│   │   │   ├── AuthContext.js
│   │   │   └── AuthProvider.jsx
│   │   ├── routes
│   │   │   └── index.jsx
│   │   ├── services
│   │   │   └── api.js
│   │   ├── views
│   │   │   ├── admin
│   │   │   │   ├── users
│   │   │   │   │   ├── create.jsx
│   │   │   │   │   ├── edit.jsx
│   │   │   │   │   └── index.jsx
│   │   │   │   └── index.jsx
│   │   │   ├── auth
│   │   │   │   ├── login.jsx
│   │   │   │   └── register.jsx
│   │   │   └── index.jsx
│   │   ├── App.css
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── index.html
│   ├── package-lock.json
│   ├── package.json
│   ├── README.md
│   └── vite.config.js
└── README.md
```
