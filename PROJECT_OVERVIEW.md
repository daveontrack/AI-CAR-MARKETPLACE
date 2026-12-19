# AI Car Marketplace — Project Overview

## What is it?

AI Car Marketplace is a full-stack web application for buying and selling cars.
It is called "Vehiql" (Vehiql Motors). The app lets people browse cars, search
with filters, save favorites, book test drives, and contact the dealership.
Admins can add, edit, and remove car listings.

The app is built with Next.js 15, Prisma, PostgreSQL (via Supabase), Clerk for
auth, Supabase Storage for images, Google Gemini AI for image search and
auto-fill, Tailwind CSS, Shadcn UI, and ArcJet for rate limiting.

## What problem does it solve?

Buying a car is hard when listings are scattered and search is slow. This
platform puts all cars in one place and makes search fast. It also helps
sellers list a car quickly: upload a photo and AI fills in the details
(make, model, year, color, and so on). It reduces manual data entry and
helps buyers find the right car faster.

## Who are the target users?

- **Car buyers.** People who want to browse, filter, and compare cars, save
  favorites, and book test drives.
- **Car sellers / admins.** Dealership staff who manage the inventory:
  add new cars, upload images, set status, and mark cars as featured.
- **Dealership managers.** People who configure dealership info and working
  hours for test drives.

## What makes it different?

- **AI image search.** A buyer can upload a photo of a car they like. The app
  uses Google Gemini to find the make, body type, and color, then shows
  matching cars.
- **AI auto-fill for listings.** An admin uploads a car photo. The app extracts
  make, model, year, color, body type, fuel type, transmission, mileage,
  price, and description. This saves time when adding a car.
- **Test drive booking.** Buyers can book a test drive for a specific date and
  time. The booking respects dealership working hours.
- **Saved cars (wishlist).** Users can save cars and view them later.
- **Admin dashboard.** Admins manage cars, test drive requests, and settings
  from one place.
- **Rate limiting.** ArcJet protects the AI search endpoint from abuse.

## Main features

### For buyers
- Browse all available cars with pagination.
- Filter by make, body type, fuel type, transmission, and price range.
- Search by keyword (make, model, description).
- Sort by newest, price low to high, or price high to low.
- View car details: images, specs, price, and dealership test drive info.
- Save and unsave cars to a personal wishlist.
- Book a test drive for a chosen date and time.
- AI image search: upload a photo to find similar cars.

### For admins
- Add a new car with an AI-filled form and image uploads.
- Edit car status (available, unavailable, sold) and featured flag.
- Delete a car and its images from storage.
- View and manage test drive bookings.
- Configure dealership info and working hours.

### Platform features
- Authentication and roles (user / admin) via Clerk.
- Database storage with Prisma and PostgreSQL.
- Image storage with Supabase.
- Responsive UI with Tailwind CSS and Shadcn UI components.
- Toast notifications for user feedback.

## Tech stack

- Framework: Next.js 15 (App Router, Turbopack)
- Language: JavaScript (React 19)
- Styling: Tailwind CSS, Shadcn UI, Radix UI
- Database: PostgreSQL via Prisma
- Auth: Clerk
- Storage: Supabase
- AI: Google Gemini (`gemini-1.5-flash`)
- Rate limiting: ArcJet
- Forms: React Hook Form + Zod
