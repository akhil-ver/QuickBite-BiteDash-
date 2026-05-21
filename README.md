# QuickBite (BiteDash)

<div align="center">
  <h3>A Premium Online Food Delivery Platform</h3>
</div>

## Overview

QuickBite (internally referred to as BiteDash) is a full-stack food ordering platform built with React, Firebase, and Tailwind CSS. It features a modern, responsive UI designed for a seamless user experience, whether you're a customer ordering food or a restaurant partner managing your menu.

Complete project documentation is available here:
- [Project Documentation](./docs/PROJECT_DOCUMENTATION.md)

## Key Features

- **Customer Experience:** Browse categories, add items to a real-time cart, and checkout with specific delivery details.
- **Partner System:** Apply to become a restaurant partner. Once approved, partners get restricted access to an admin dashboard to manage their own menu items.
- **Admin Dashboard:** Full menu CRUD operations, order status updates, and partner application management.
- **Authentication:** Secure email/password authentication via Firebase.
- **Role-based Access:** Differentiates between normal users, restricted admins (partners), and full admins.

## Tech Stack

- **Frontend:** React 19, TypeScript, Vite
- **Styling:** Tailwind CSS v4
- **Backend Services:** Firebase (Auth & Firestore)
- **Icons & Animations:** Lucide React, Motion

## Run Locally

**Prerequisites:** Node.js (v20, v22, v23, v24, or v25 recommended)

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Configure Environment:**
   Create a `.env.local` file in the root directory and add your Firebase credentials:
   ```env
   VITE_FIREBASE_API_KEY=your_api_key
   VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
   VITE_FIREBASE_PROJECT_ID=your_project_id
   VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
   VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
   VITE_FIREBASE_APP_ID=your_app_id
   ```
   *Optional:* Add `VITE_PARTNER_ADMIN_EMAILS=email1@example.com` to grant admin panel access directly to specific accounts.

3. **Run the development server:**
   ```bash
   npm run dev
   ```

## License

© 2026 QuickBite Food Delivery.
