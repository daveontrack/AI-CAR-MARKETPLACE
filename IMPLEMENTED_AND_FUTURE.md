# Implemented and Future Features

## Implemented (already in the app)

### Buyer features
- Browse all available cars with pagination.
- Filter cars by make, body type, fuel type, transmission, and price range.
- Search cars by keyword (make, model, description).
- Sort cars by newest, price low to high, or price high to low.
- View car details with images, specs, and price.
- Save and unsave cars to a personal wishlist.
- Book a test drive for a chosen date and time.
- AI image search: upload a photo to find similar cars.

### Admin features
- Add a new car with an AI-filled form and image uploads.
- Edit car status (available, unavailable, sold) and featured flag.
- Delete a car and its images from storage.
- View and manage test drive bookings.
- Configure dealership info and working hours.

### Platform features
- Authentication and roles (user / admin) with Clerk.
- Database storage with Prisma and PostgreSQL.
- Image storage with Supabase.
- Responsive UI with Tailwind CSS and Shadcn UI.
- Toast notifications for user feedback.
- Rate limiting on the AI search endpoint with ArcJet.

## Future (planned or possible next steps)

### Buyer features
- Online payment or deposit for a car.
- Car comparison tool (compare two or more cars side by side).
- User reviews and ratings for cars and dealerships.
- Chat or messaging between buyer and seller.
- Email and SMS notifications for booking status.
- Map view showing dealership location.
- Advanced search with more filters (year, mileage, color, seats).

### Admin features
- Bulk import of cars from a CSV file.
- Sales reports and analytics dashboard.
- Multi-dealership support.
- Role-based permissions beyond user and admin.
- Image editing and reordering for a car.

### Platform features
- Mobile app (React Native or PWA).
- Multi-language support.
- Dark mode improvements.
- Better SEO and performance optimization.
- Automated tests (unit and end-to-end).
- CI/CD pipeline for automatic deploys.
- Caching for faster page loads.
