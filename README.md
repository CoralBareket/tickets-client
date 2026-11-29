# Tickets Client

A React web app for managing support tickets: list, filter, search, create, change status and delete.

This is the assignment Part B client side. It talks to the **[tickets-api](https://github.com/CoralBareket/tickets-api)** backend.

![Screenshot](docs/screenshot.png)

## Tech stack

- React 19 + TypeScript
- Vite
- Tailwind CSS v4

## Getting started

**Prerequisites:** Node.js 20.19+, and the API running locally.

1. Start the API (see the [tickets-api README](https://github.com/CoralBareket/tickets-api)). It runs on `http://localhost:5115`.
2. Run the client:

```bash
git clone https://github.com/CoralBareket/tickets-client.git
cd tickets-client
npm install
npm run dev
```

3. Open **http://localhost:5173**

**API address:** the client uses `http://localhost:5115` by default. To change it, copy `.env.example` to `.env` and edit `VITE_API_BASE_URL`.