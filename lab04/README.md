# 953261 Lab 4 — Kad Café Server (Node.js + Express 5)

| | |
|---|---|
| **Name** | Phirawat Kanjananuchit |
| **Nickname** | Flow |
| **Student ID** | 692115033 |
| **Section** | 701 |

## How to run

```bash
cd lab04
npm install      # once, after git clone: downloads Express into node_modules
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My API

| Request | Answer |
|---|---|
| `GET /api/shop` | 200, the shop |
| `GET /api/hello` | 200, hello message |
| `GET /api/menu` | 200, all menu items |
| `GET /api/menu?category=drink` | 200, all menu items filtered by category |
| `GET /api/menu/:id` | 200, menu item; 404 if not found |
| `POST /api/orders` | 201, create a new order; 400 if input in invalid |
| `GET /api/orders` | 200, all orders |
| `DELETE /api/orders/:id` | 204, deletes an order; 404 if not found |
| `Any other /api route` | 404, route not found |


## Screenshot

![My Kad Café order page](screenshot.png)

## What I learned today

A 400 status code means the request contains invalid data, while a 404 status code means the requested resource or route cannot be found.

## AI-use statement

I used ChatGPT to help troubleshoot PowerShell API requests, and understand HTTP response status codes.