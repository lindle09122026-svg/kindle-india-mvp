# Kindle India MVP - System Architecture

## Tech Stack
- **Mobile Reader App (`reader_app/`):** Flutter (Android/iOS)
- **Web Storefront & Author Portal (`web_store/`):** Next.js + Tailwind CSS
- **Backend, Auth & Storage:** Supabase (PostgreSQL)
- **Payments & Payouts:** Razorpay (UPI Intent + NEFT/IMPS)

## Core Principle
- All INR/UPI purchases happen on the mobile-responsive Web Store to avoid 15-30% app store commissions.
- Purchased books sync immediately to the Flutter Reader App via Supabase.
