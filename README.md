# ComboPads — Real Estate & Estate Rental Management System

**ComboPads** is a full-stack real estate management web application designed to streamline estate operations—from showcasing vacant rental properties and capturing sales leads to managing properties through an integrated admin dashboard.

🔗 **Live Demo:** [combopads.pages.dev](https://pages.dev)
git clone https://github.com/genius-frank/combopads.git
---

##  Key Features

###  Public & Tenant Experience
* **Property Listings & Discovery:** Clean, responsive showcase of available residential properties and estate units with details and visuals.
* **Sales Leads & Inquiries:** Built-in inquiry and lead capture flow connecting prospective tenants directly with estate management.
* **Mobile-First Design:** Fully responsive interface built for smooth browsing on phones, tablets, and desktops.

###  Admin & Management Center
* **Property Management:** Add, update, and organize rental properties and estate units from a centralized dashboard.
* **Sales Leads Tracking:** View and manage incoming tenant leads and rental applications in real time.
* **Serverless API Backend:** Fast, scalable backend endpoints powered by Cloudflare Pages Functions.

---

##  Tech Stack

* **Frontend:** HTML5, CSS3, Vanilla JavaScript (`public/`, `src/`)
* **Backend & APIs:** Node.js (`server.js`), Cloudflare Pages Functions (`functions/api/`)
* **Deployment & Edge Hosting:** Cloudflare Pages (`wrangler.toml`)

---

## Project Structure

```text
combopads/
├── functions/api/          # Serverless API edge endpoints
├── public/                 # Static frontend assets & pages
├── src/                    # Core application logic & UI modules
├── server.js               # Local Node.js development server
├── db.js                   # Database connection & data layer
├── wrangler.toml           # Cloudflare Pages configuration
├── .env.example            # Environment variable template
└── package.json            # Dependencies & scripts
```

---

##  Running Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com
   cd combopads
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   *(Update `.env` with your local database/API credentials.)*

4. **Start the local server**
   ```bash
   npm start
   ```
   *(Or run with Wrangler for Cloudflare Pages emulation: `npx wrangler pages dev public`)*

---

## 📸 Screenshots
<img width="1920" height="1080" alt="comcom" src="https://github.com/user-attachments/assets/fba8352f-e9ce-4f6a-81aa-e043b572eeb8" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/406111bd-d31a-415c-8d8d-8d2091e8b6df" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2c5209db-4e5b-44d3-a833-4b7ee8dfb016" />



---

## 👨‍💻 Author

**Frank (`@genius-frank`)** — Computer Science & Software Engineering Graduate  
*Available for freelance web development, full-stack web apps, and custom business automation.*
