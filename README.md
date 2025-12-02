-

# 📌 course-fizzi-next — Full Stack Event Organiser

*A modern event organiser app built using Next.js, Tailwind CSS, and shadcn/ui.*

---

## 📍 Metadata

| Field                 | Value                                                               |
| --------------------- | ------------------------------------------------------------------- |
| **Repository Name**   | `course-fizzi-next`                                                 |
| **Primary Tech**      | Next.js, TypeScript, Tailwind CSS, shadcn/ui                        |
| **License**           | Apache License 2.0                                                  |
| **Core Contributors** | **Jiya**, **Vidhi**                                                 |
| **Maintainers**       | prismicio-community                                                 |
| **Purpose**           | Tutorial/starter template for building a full-stack event organiser |

---

## ✨ Overview

This repository contains a complete starter application for a **Full Stack Event Organiser**, designed to help developers learn and build modern, scalable web apps using:

* **Next.js** (App Router)
* **Tailwind CSS** for styling
* **shadcn/ui** component library
* Optional integrations such as authentication, CMS, Unsplash & AI APIs
* Example `.env` structure for realistic development workflows

It is ideal for **beginners**, **students**, and **developers learning full-stack Next.js**.

---

## 👩‍💻 Authors & Contributors

This project includes contributions from:

### ⭐ Core Contributors

* **Jiya** — UI development, component structuring, Tailwind integration
* **Vidhi** — Environment setup, configuration, and workflow organisation

### 🌐 Community Maintainers

* prismicio-community
* Additional GitHub contributors

> Want your name added? Contribute and open a pull request!

---

## 🚀 Features

* Fully responsive modern UI
* Built with **Next.js App Router**
* Utility-first styling with **Tailwind CSS**
* Customisable components via **shadcn/ui**
* Authentication-ready structure
* API integration-ready structure
* Developer-friendly folder organization
* Production-ready build tools

---

## 📦 Requirements

Before starting, ensure you have:

* **Node.js 18+**
* **npm** or **yarn**
* **Git**
* API keys if you choose to enable integrations (Clerk, Unsplash, Gemini, etc.)

---

## 🛠️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/prismicio-community/course-fizzi-next.git
cd course-fizzi-next
```

### 2️⃣ Install Dependencies

```bash
npm install
# or
yarn
```

### 3️⃣ Create the `.env` File

Create a new `.env` file in the project root and paste the following:

```
# Deployment used by npx convex dev
CONVEX_DEPLOYMENT=

NEXT_PUBLIC_CONVEX_URL=

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=

NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

CLERK_JWT_ISSUER_DOMAIN=

NEXT_PUBLIC_UNSPLASH_ACCESS_KEY=

GEMINI_API_KEY=
```

Fill the values with your actual API keys.

---

## 🧪 Running the Project (Local Development)

Start the app:

```bash
npm run dev
# or
yarn dev
```

If the tutorial includes `convex`:

```bash
npx convex dev
```

Open your browser at:

```
http://localhost:3000
```

---

## 🧱 Build for Production

```bash
npm run build
npm start
```

---

## 🌍 Deployment

Supports:

* **Vercel** (recommended)
* **Netlify**
* **AWS / GCP / Azure**
* Docker / custom servers

Make sure to **add environment variables** in the deployment dashboard.

---

## 📁 Suggested Folder Structure (General)

```
/
├─ app/               → Next.js app router pages
├─ components/        → UI components (shadcn/ui)
├─ lib/               → Utility functions
├─ public/            → Static assets
├─ styles/            → Global styles (Tailwind)
├─ .env               → Environment variables
├─ package.json
└─ README.md
```

---

## 🤝 Contributing

We welcome contributions!
To contribute:

1. **Fork** the repository
2. Create a new branch
3. Make your changes
4. Open a **Pull Request**

---

## 📜 License

This project is licensed under the **Apache License 2.0**.
You are free to use, modify, and distribute with attribution.

---

## ❤️ Acknowledgements

Special thanks to:

* **Jiya** and **Vidhi** for dedicated contributions
* prismicio-community for the tutorial base
* The open-source community for tools & inspiration

---!
