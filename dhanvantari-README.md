# Dhanvantari Vatika

An Ayurvedic garden and store app for Android and iOS, built with Expo and React Native. Browse healing plants and herbs, read Ayurveda tips, shop for products, and walk through a 3D VR garden.

## Features

- Herb and healing-plant catalogue with categories, search and detail views
- Store with featured products, cart and checkout
- VR garden view built with Babylon.js
- Ayurveda wisdom cards and daily tips
- User profile, notifications and camera support
- Stripe payments through a small Express server in `server/`

## Stack

- Expo + React Native + TypeScript, expo-router for navigation
- Babylon.js and three.js for the 3D garden
- Stripe React Native for payments
- Express + Stripe on the server side

## Run it

```bash
npm install
npx expo start
```

Copy `.env.sample` to `.env` and fill in your keys first. The payment server runs separately:

```bash
cd server
npm install
npm start
```
