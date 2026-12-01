# Barber Web

Management platform for barbershops: clients book appointments online, and the shop manages barbers, services and loyalty points.

**[Live demo](https://barberjr.netlify.app/)**

## Features

- Sign in with email and password or with Google (OAuth)
- Barber profiles with specialties, schedule and reviews
- Appointment booking and appointment history
- Loyalty points: earned on completed appointments and redeemable when booking
- Three roles: client, barber and admin
- Admin panels for barbers, services, users and appointments

## Stack

React · TypeScript · Vite · Tailwind CSS · Supabase · Capacitor (Android and iOS) · PWA

## Run locally

Requires Node.js.

```bash
npm install
npm run dev
```

The Supabase URL and public (anon) key are set in `supabaseClient.ts`. To use your own backend, replace them with the values of your Supabase project.

## Project structure

| Folder | Content |
|:--|:--|
| `pages/` | Screens for clients and administrators |
| `components/` | Shared layout |
| `context/` | Authentication state |
| `services/` | Data access with Supabase |
| `android/`, `ios/` | Capacitor native projects |
