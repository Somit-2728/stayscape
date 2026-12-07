# StayScape — Vacation Rental & Property Listing Platform

**StayScape** is a full-stack property listing and vacation rental web application built with **Node.js**, **Express.js**, **MongoDB**, and **EJS**. It enables users to explore destination stays, view detailed property pages, and create, edit, or delete property listings through a clean, responsive server-rendered interface.

---

## Key Features

* **Complete Property CRUD Operations:**
  * Browse all available stays with pricing formatted in INR (`₹/night`) and high-resolution property cards.
  * View individual property details including descriptions, nightly pricing, location, and country.
  * Add new listings, update existing property details, and delete listings using RESTful routes powered by `method-override`.
* **Modular Server-Side Templating:**
  * Built with **EJS** and **ejs-mate** boilerplate layouts, reusable navbar and footer partials, and responsive grid styling.
* **Database Modeling & Seeding:**
  * Structured MongoDB schemas defined via **Mongoose** (`Listing` model) along with an initialization script (`init/index.js`) to populate sample property data quickly.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Node.js, Express.js, Method-Override |
| **Database** | MongoDB, Mongoose ODM |
| **Frontend** | EJS, EJS-Mate, HTML5, CSS3, Bootstrap / Font Awesome |
| **Tools** | Git, GitHub, npm |

---

## Project Structure

```text
MAJORPROJECT/
├── init/            # Sample listing data & database seeding script
├── models/          # Mongoose schemas (Listing.js)
├── public/          # Static assets (CSS stylesheets, JS, images)
├── views/           # EJS templates
│   ├── includes/    # Reusable navbar and footer partials
│   ├── layouts/     # Master boilerplate layout
│   └── listings/    # Index, show, new, and edit listing views
└── app.js           # Express server configuration & RESTful routes

Local Setup & Installation
1. Prerequisites
Node.js (v18+ recommended) & npm

MongoDB running locally on default port 27017

2. Clone the Repository
Bash
git clone [https://github.com/Somit-2728/stayscape.git](https://github.com/Somit-2728/stayscape.git)
cd stayscape
3. Install Dependencies
Bash
npm install
4. Seed Sample Data (Optional)
To populate your local MongoDB database (wanderlust) with initial property listings:

Bash
node init/index.js
5. Run the Application
Bash
node app.js
Open your browser and visit http://localhost:7070/listings.

Author
Somit Kadam

GitHub: @Somit-2728


---

### Push `README.md` to GitHub
Save `README.md` (`Ctrl + S`), then run these commands in your VS Code terminal:
```powershell
git add README.md
git commit -m "docs: add StayScape project README with setup and architecture"
git push
