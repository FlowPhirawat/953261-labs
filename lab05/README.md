# 953261 Lab 5 — Kad Café Website (EJS)

| | |
|---|---|
| **Name** | Phirawat Kanjananuchit |
| **Nickname** | Flow |
| **Student ID** | 692115033 |
| **Section** | 701 |

## How to run

```bash
cd lab05
npm install      # once, after git clone: downloads Express and EJS into node_modules
npm test         # Tasks 1–6
npm start        # http://localhost:3000   (stop with Ctrl + C)
```

## My pages

| Address | Template | Data it gets |
|---|---|---|
| `/` | `home.ejs` | `title`, `shop` |
| `/menu` | `menu.ejs` | `title`, `menu` |
| `/menu/:id` | `item.ejs` | `title`, `item` |
| `/about` | `about.ejs` | `title`, `shop` |
| `Any unknown address` | `404.ejs` | `title` |


## Screenshot

![My Kad Café menu page](screenshot.png)

## What I learned today

I learned that <% %> is used to run JavaScript code, such as loops and if statements, without displaying the code. <%= %> is used to display values in HTML, while <%- %> is used to include other EJS templates.

## AI-use statement

I used ChatGPT to explain EJS syntax, and troubleshoot errors.
