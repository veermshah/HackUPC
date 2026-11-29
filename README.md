# Midpoint

An AI group travel planner built at HackUPC 2025, where it won MLH Best Use of MongoDB Atlas.

Each friend fills in a short form with their interests, budget and free dates. Gemini combines the answers into trip options that work for the whole group, with typical restaurants, events during the trip and the CO2 cost of each option.

## Built with

- Next.js and React, with Chart.js and Spline for the interface
- Auth0 for sign-in
- MongoDB for users and group preferences
- Gemini API for the trip recommendations

## Run it

```
cd frontend
cp .env.example .env.local
npm install
npm run dev
```

Fill in `.env.local` with your own Auth0, MongoDB, Gemini, Skyscanner and Unsplash keys. Keys are read from environment variables, so never commit `.env.local`.

[Devpost](https://devpost.com/software/a-wk0ple) · [Demo video](https://www.youtube.com/watch?v=Wjn4VzHQaKI)
