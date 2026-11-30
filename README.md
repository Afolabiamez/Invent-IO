# 🚀 Invent-IO
### Intelligent Inventory Management for African SMEs

<p align="center">
  <strong>Receive payments. Capture sales. Keep inventory.</strong>
</p>

<p align="center">
  An inventory management solution designed around the everyday behaviour of African merchants, making inventory tracking easier by connecting the payment experience directly to inventory management.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Active_Development-brightgreen?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-Web_Application-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Market-African_SMEs-orange?style=for-the-badge" />
</p>

---

## 💡 About Invent-IO

Invent-IO is an intelligent inventory management platform built to help small and medium-sized businesses (SMEs) manage stock, track sales, and maintain better visibility into their business operations.

Traditional inventory systems generally expect merchants to record products and sales before or during a transaction. While this workflow works well for established retail operations and supermarkets, it introduces friction for smaller merchants who often prioritise completing sales and receiving payments over updating inventory records.

**Invent-IO approaches the problem differently.**

Instead of forcing merchants to change their existing habits, Invent-IO brings inventory management closer to an activity they already pay attention to: receiving payment notifications.

By connecting the payment notification experience with inventory capture, the platform creates a more natural opportunity for merchants to record what they have sold.

## 🎯 The Problem We're Solving

For many African SMEs, inventory management is not necessarily a lack of awareness. It is a problem of workflow and consistency.

Merchants frequently:
- Complete sales without updating their inventory.
- Prioritise receiving payment over recording sold products.
- Rely on manual stock tracking and memory.
- Lose visibility into actual stock movement.
- Struggle to maintain accurate inventory records as transactions increase.

Traditional inventory solutions often introduce additional steps into an already busy sales process.

Invent-IO aims to remove that friction.

## ⚡ What Makes Invent-IO Different?

### Payment-triggered inventory capture

The central idea behind Invent-IO is to use the merchant's existing payment notification experience as an entry point for inventory management.

**How the workflow works:**

1. **Payment received:** A merchant receives a credit notification for a customer transaction.
2. **Transaction recognition:** Invent-IO uses the associated transaction information, including the payment amount and available details.
3. **Payment notification experience:** The application presents a corresponding payment notification experience on the merchant's screen.
4. **Inventory prompt:** An embedded *Keep Inventory* action encourages the merchant to record the products associated with that sale.
5. **Inventory update:** The merchant can proceed to capture the relevant inventory movement.

The objective is to connect two activities that traditionally happen separately: receiving payment and recording inventory.

> **Our philosophy:** Don't force merchants to develop entirely new habits. Build better business workflows around the habits they already have.

## 🏪 Designed for African SMEs

Invent-IO is designed with the realities of small businesses in African markets in mind.

Rather than assuming every merchant operates like a supermarket or established retail chain, the platform considers the everyday behaviours, operational limitations and transaction patterns of smaller businesses.

The goal is to make effective inventory management more accessible, practical and consistent.

## 🧩 Technology Stack

The application uses a modern web technology stack, combining a React frontend with a structured backend architecture.

### Frontend
<p>
  <img src="https://skillicons.dev/icons?i=react,js,html,css" />
</p>

- React 19
- React DOM
- JavaScript
- esbuild

### Backend
<p>
  <img src="https://skillicons.dev/icons?i=nodejs,nestjs,ts" />
</p>

- Node.js
- NestJS
- TypeScript
- REST API architecture

### Database & Data Management
<p>
  <img src="https://skillicons.dev/icons?i=postgres,prisma,redis" />
</p>

- PostgreSQL
- Prisma ORM
- Redis
- BullMQ for background job processing

### Real-Time Communication & Security

- Socket.IO
- JWT Authentication
- Passport.js
- Argon2 password hashing
- Web Push Notifications

### API Documentation & Testing

- Swagger / OpenAPI
- Jest
- Playwright
- Supertest

### Cloud Infrastructure & Deployment
<p>
  <img src="https://skillicons.dev/icons?i=railway,github,docker" />
</p>

- Railway – Application deployment and hosting
- Custom `.com.ng` domain configuration
- GitHub – Source code management and collaboration

*Note: The icons above represent the documented or reported technologies used in the project. They do not imply that every listed technology was used in every deployment environment.*

## 🏗️ Application Architecture

Invent-IO separates its application into two primary components:

```text
                 INVENT-IO PLATFORM
                         |
             +-----------+-----------+
             |                       |
        FRONTEND                 BACKEND
             |                       |
        React 19                 NestJS
             |                       |
             |                  REST APIs
             |                       |
             |              +--------+--------+
             |              |        |        |
             |          PostgreSQL  Redis   Services
             |              |        |
             |           Prisma    BullMQ
             |                       |
             +------ API / Real-time+
                         |
                   Merchant Experience
```

The frontend provides the merchant facing experience, while the backend manages application logic, data operations, authentication and supporting services.

Redis and BullMQ provide infrastructure for background processing, while Socket.IO supports real time communication capabilities.

## ☁️ Cloud Engineering & Deployment

A key part of bringing Invent-IO to life was making the application accessible beyond the development environment.

My contribution to the project was focused on cloud engineering and deployment.

**My responsibilities included:**

- Deploying the application and making it accessible online.
- Working with the deployment environment for the frontend and backend.
- Configuring and connecting the custom `.com.ng` domain.
- Setting up the domain configuration required to make the application accessible through its branded web address.
- Supporting the transition from application development to an accessible deployed product.

This provided practical experience working with application hosting, deployment workflows, domain configuration and the operational requirements of taking a software product online.

## 👨‍💻 Project Structure

```text
Invent-IO/
│
├── backend/
│   ├── src/
│   ├── prisma/
│   ├── test/
│   └── package.json
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── tests/
│   └── package.json
│
└── README.md
```

The backend and frontend are maintained as separate application components within the same repository.

## 🌍 Vision

We believe inventory management should not be an additional burden on small business owners.

For African SMEs to grow sustainably, merchants need better visibility into their stock, sales and business operations without having to fight complicated software workflows.

Invent-IO is built around a simple idea:

**Make inventory management a natural extension of doing business, not another task merchants have to remember.**

---

## 🤝 Contributors

Invent-IO was developed through collaboration between software engineers and cloud engineering contributions.

**Cloud Engineering & Deployment**

Afolabi James

- Application deployment
- Cloud hosting configuration
- Custom domain configuration
- Deployment and accessibility

---

<p align="center">
  <strong>Invent-IO — Smarter Inventory. Simpler Business.</strong>
</p>

<p align="center">
  Built to help African businesses keep better track of what they sell.
</p>
