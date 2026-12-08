Here’s a polished version that presents Mamigloexclusive as both a real fashion accessories business and a project you designed. It should work well for a job interviewer or accelerator application.

# Mamigloexclusive

**A digital storefront for a Nigerian fashion accessories business**

Mamigloexclusive is my fashion accessories business, created to help customers discover and order products online. I designed and built this storefront to give the business a professional online presence and make shopping more convenient.

## The business

Mamigloexclusive serves customers in Nigeria with a curated range of fashion accessories. The storefront brings the product catalogue, shopping cart, and order process together in one place, while giving customers a direct way to contact the business.

## What customers can do

- Browse products and categories
- View product details and images
- Add items to a persistent shopping cart
- Place order requests and choose OPay bank transfer or cash on delivery
- Contact the business through WhatsApp

Bank transfers are verified manually by the business. Online card payments are not currently available.

## Business management

The store includes an admin area for managing products, categories, and orders. Administrators can review incoming orders and update catalogue information, helping the business keep its online shop current.

## Design and technology

I designed and developed the storefront with a responsive layout for mobile and desktop.

- **Frontend:** React and Vite
- **Backend services:** Supabase for authentication, database, and server functions
- **Media:** Cloudinary for new image uploads
- **Deployment:** Vercel-ready frontend

The project also includes a Journal section for publishing editorial content and collecting newsletter subscriptions.

## Run locally

You’ll need Node.js 22.12 or later and npm.

```powershell
npm.cmd install
Copy-Item .env.example .env
```

Add the Supabase project URL and publishable key to `.env`:

```env
VITE_SUPABASE_URL=your-supabase-project-url
VITE_SUPABASE_PUBLISHABLE_KEY=your-supabase-publishable-key
```

Start the development server:

```powershell
npm.cmd run dev
```

Then open `http://localhost:5173`.

## Project status

The storefront interface and admin experience are in place. The Supabase migrations, server functions, and Cloudinary upload service still need to be configured in the hosted project before all production features are ready. Local catalogue and order records are demo data and should not be treated as live business records.

## What I learned

Building Mamigloexclusive gave me practical experience connecting a customer-facing storefront with business workflows. The project brought together responsive interface design, product and order management, authentication, database planning, media uploads, and the details involved in preparing an online store for launch.

 

-ive  Completed Supabase setup and deploy the required server functions
- Configured and verify Cloudinary uploads
- Test the order and admin workflows with real business settings
- Choose suitable commercial hosting and prepare the store for launch
::
