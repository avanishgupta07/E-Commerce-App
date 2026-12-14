# Shopping Complex — E-commerce Web Application

A full-stack e-commerce application built with the MERN stack. The documented user flow covers account registration and login, product browsing, cart management, and checkout.

## Features

- User registration and login with JWT-based authentication
- Product catalogue with product details, prices, descriptions, and images
- Shopping cart workflow
- Responsive interface for desktop, tablet, and mobile screens

## Technology

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | Node.js, Express |
| Database | MongoDB |
| Authentication | JSON Web Tokens |
| Styling | Bootstrap |

## Getting started

### Prerequisites

- Node.js and npm
- MongoDB instance or connection string

### Clone the repository

```bash
git clone https://github.com/avanishgupta07/E-Commerce-App.git
cd E-Commerce-App
```

### Install and run

Inspect the frontend and backend directories for their package manifests and scripts. Install dependencies in each application directory, configure the MongoDB connection and authentication secret using local environment variables, then start the backend and frontend with their documented scripts.

> Do not commit `.env` files, database credentials, or JWT secrets.

## Engineering notes

Before deploying, validate authentication and authorization on the server, validate product and cart inputs, and keep checkout totals authoritative on the backend rather than trusting client-calculated values.

## Project status

This repository documents the implemented project scope at a high level. Exact scripts, environment variable names, payment-provider integration, and deployment steps should be confirmed against the current source before use.
